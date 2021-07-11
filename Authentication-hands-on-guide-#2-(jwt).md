### 1 - install dependencies
Let's start by installing some dependencies necessary for hashing passwords

```
# for authentication and generating tokens 
npm i @nestjs/jwt @nestjs/passport passport passport-jwt
```
### 2 - jwt constants
At the moment, we will store the jwt configuration data in a constants file

```
// src/auth/constants.ts

export const jwtConstants = {
  secret: 'mySecretKey',
  expiresIn: '2m',
};
```
expiresIn - default is a number representing milliseconds. optional string units - m / h / d / m / s 

### 3 - jwt strategy

```
// src/auth/jwt.strategy.ts

import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { Strategy, ExtractJwt } from 'passport-jwt';
import { jwtConstants } from './constants';
import { JwtPayload } from './interfaces/jwt-payload.interface';
import { DbService } from '../db/db.service';
import { User } from './interfaces/user.interface';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private readonly dbService: DbService) {
    // code for API server which needs to validate jwt token
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(), // full extractors list - https://github.com/mikenicholson/passport-jwt#included-extractors
      secretOrKey: jwtConstants.secret, // public key for symmetric signature
    });
  }

  /**
   * For the jwt-strategy, Passport first verifies the JWT's signature and
   * decodes the JSON. It then invokes our validate() method passing the
   * decoded JSON as its single parameter. Based on the way JWT signing works,
   * we're guaranteed that we're receiving a valid token that we have previously
   * signed and issued to a valid user.
   */
  async validate(
    payload: JwtPayload,
  ): Promise<User & { fromValidate: string }> {
    const { id } = payload; //<=== this is the id field saved in the payload of jwt itself!!
    console.log(`DEBUG validate: ${JSON.stringify(payload)}`);
    const userFromDb = await this.dbService.getUserById(id);

    if (!userFromDb) {
      throw new UnauthorizedException();
    }
    return { ...userFromDb, fromValidate: 'ok' };
  }
}

```
In this strategy, we tell passport we want to use jwt tokens we extract from an Authorization Bearer header. Though it is a common practice, essentially you can communicate the token from the client to the server in any way you see fit. For a full list of extractors:
[mikenicholson/passport-jwt](https://github.com/mikenicholson/passport-jwt#included-extractors)

Update as well db.service.ts with the following content:

```
// src/db/db.service.ts


import { Injectable } from '@nestjs/common';
import * as _ from 'lodash';
import * as bcrypt from 'bcryptjs';
import { User } from '../auth/interfaces/user.interface';

@Injectable()
export class DbService {
  private db: User[];

  constructor() {
    this.init();
  }

  async init(): Promise<void> {
    const password = await this.hashPasswordForFirstUser();
    this.db = [
      {
        id: '1',
        email: 'initial@mail.com',
        password,
      },
    ];
  }
  
  async hashPasswordForFirstUser(): Promise<string> {
    const salt = await bcrypt.genSalt();
    return await bcrypt.hash('Aa123456', salt);
  }

  async getUserByEmail(email: string): Promise<User | undefined> {
    return Promise.resolve(_.find(this.db, ['email', email]));
  }

  async getUserById(id: string): Promise<User | undefined> {
    return Promise.resolve(_.find(this.db, ['id', id]));
  }

  async createUser(user: User): Promise<User> {
    const newUser = {
      ...user,
      id: new Date()
        .getTime()
        .toString()
        .slice(6),
    };
    this.db.push(newUser);
    return Promise.resolve(newUser);
  }

  async getAllUsers(): Promise<User[]> {
    return Promise.resolve(this.db);
  }
}

```
### 4 - Update Auth module
```
// src/auth/auth.module.ts

import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { PassportModule } from '@nestjs/passport';
import { jwtConstants } from './constants';
import { JwtStrategy } from './jwt.strategy';
import { DbService } from 'src/db/db.service';

@Module({
  imports: [
    PassportModule.register({ defaultStrategy: 'jwt' }),// code for authentication server
    JwtModule.register({
      secret: jwtConstants.secret,
      signOptions: {
        expiresIn: jwtConstants.expiresIn,
      },
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, JwtStrategy, DbService],
  exports: [JwtStrategy, PassportModule],
})
export class AuthModule {}

```

### 5 - Update Auth Controller
```
// src/auth/auth.controller.ts

import { Body, Controller, Get, HttpCode, Post, Req, UseGuards } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';
import { DbService } from 'src/db/db.service';
import { AuthService } from './auth.service';
import { AuthCredentialsDto } from './dto/auth-credentials.dto';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService, private readonly dbService: DbService) {}

  @Post('/signup')
  async signup(@Body() dto: AuthCredentialsDto): Promise<string>  {
    // console.log({ dto });
    return this.authService.signup(dto);
  }

  @Post('/signin')
  @HttpCode(200)
  async signin(@Body() dto: AuthCredentialsDto): Promise<{ accessToken: string }>  {
    // console.log({ dto });
    return this.authService.signin(dto);
  }

  @Get('/user')
  @UseGuards(AuthGuard()) // it is the defשult of AuthGuard('jwt')
  test(@Req() req) {
    // console.log(`/user - ${req.user}`);
    return req.user;
  }

  @Get('/users')
  @UseGuards(AuthGuard()) // it is the defsult of AuthGuard('jwt')
  test2(@Req() req) {
     return this.dbService.getAllUsers()
  }
}

```
We've added a test route to illustrate protected routes using the @UseGuards decorator. If we'll try to access this test route without signing in first, we'll get an unauthorized error as a response. We can apply the @UseGuards decorator per route, per Controller, per Module, or globally. 

### 6 - Update Auth Service
```
// src/auth/auth.service.ts

import {
  ConflictException,
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';
import { AuthCredentialsDto } from './dto/auth-credentials.dto';
import * as bcrypt from 'bcryptjs';
import { JwtService } from '@nestjs/jwt';
import { JwtPayload } from './interfaces/jwt-payload.interface';
import { DbService } from 'src/db/db.service';

@Injectable()
export class AuthService {
  constructor(
    private readonly dbService: DbService,
    private readonly jwtService: JwtService,
  ) {}

  async signup(dto: AuthCredentialsDto): Promise<string> {
    const { email, password } = dto;

    const user = await this.dbService.getUserByEmail(email);
    if (user) {
      // user already exists
      throw new ConflictException('User with that email already exists');
    }

    const salt = await bcrypt.genSalt();
    const hashedPassword = await bcrypt.hash(password, salt);
    console.log({ salt, hashedPassword });

    const newUser = await this.dbService.createUser({
      email,
      password: hashedPassword,
    });

    return `User successfully created: ${newUser.id}`;
  }

  async signin(dto: AuthCredentialsDto): Promise<{ accessToken: string }> {
    const { email, password } = dto;
    const user = await this.dbService.getUserByEmail(email);

    //if no user found...
    if (!user) {
      throw new UnauthorizedException('Wrong credentials...');
    }

    // check if the password is valid
    const validPassword = await bcrypt.compare(password, user.password);
    if (!validPassword) {
      throw new UnauthorizedException('Wrong credentials...');
    }

    const payload: JwtPayload = { id: user.id }; // payload of jwt, used later to fetch in db user by id
    const accessToken = this.jwtService.sign(payload);

    return { accessToken };
  }
}

```
We're using an interface as a best practice to define the payload we'll be storing in the jwt token. We can store anything we want like an id or roles. Generally, we need to remember we're not supposed to store in the payload sensitive data like user passwords etc, as we need to assume that the payload is exposed as you saw in jwt.io


### 7 - Add interfaces

```
// src/auth/interfaces/jwt-payload.interface.ts

export interface JwtPayload {
  id: string;
}

// src/auth/interfaces/user.interface.ts

export interface User {
  email: string;
  password: string;
  id?: string;
}

```

### 8 - Test your app

Test the protected /test route using postman, make sure you fail with an unauthorized error response before signing in. After you log in, use the accessToken in the /test route as an Authorisation Bearer header. Make sure you can access the protected /test route using the token and that you fail again once the token is expired (we set it to expire after 2 minutes for debugging purposes...)
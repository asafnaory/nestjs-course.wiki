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
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      secretOrKey: jwtConstants.secret,
    });
  }

  async validate(payload: JwtPayload): Promise<User> {
    const { id } = payload;
    const user = await this.dbService.getUserById(id);

    if (!user) {
      throw new UnauthorizedException();
    }
    return user;
  }
}

```
In this strategy, we tell passport we want to use jwt tokens we extract from an Authorisation Bearer header. Though it is a common practice, essentially you can communicate the token from the client to the server in any way you see fit. For a full list of extractors:
[mikenicholson/passport-jwt](https://github.com/mikenicholson/passport-jwt#included-extractors)

Update as well db.service.ts with the following function:

```
async getUserById(id: string): Promise<User | undefined> {
    return Promise.resolve(_.find(this.db, ['id', id]));
  }
```
### 4 - Update Auth module
```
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
    PassportModule.register({ defaultStrategy: 'jwt' }),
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
import { Body, Controller, Get, HttpCode, Post, Req, UseGuards } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';
import { AuthService } from './auth.service';
import { AuthCredentialsDto } from './dto/auth-credentials.dto';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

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

  @Get('/test')
  @UseGuards(AuthGuard())
  test(@Req() req) {
    console.log(`/test - ${req.user}`);
    return req.user;
  }

  @Get('/test2')
  @UseGuards(AuthGuard())
  test2(@Req() req) {
    console.log(`/test2 - ${req.user}`);
    return req.user;
  }
}
```
We've added a test route to illustrate protected routes using the @UseGuards decorator. If we'll try to access this test route without signing in first, we'll get an unauthorized error as a response. We can apply the @UseGuards decorator per route, per Controller, per Module, or globally. 
### 6 - Update Auth Service
```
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

  async signin(dto: AuthCredentialsDto): Promise<{ accessToken: string }>  {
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

	const payload: JwtPayload = { id: user.id };
    const accessToken = this.jwtService.sign(payload);

    return { accessToken };
  }
}
```
We're using an interface as a best practice to define the payload we'll be storing in the jwt token. We can store anything we want like an id or roles. Generally, we need to remember we're not supposed to store in the payload sensitive data like user passwords etc, as we need to assume that the payload is exposed as you saw in jwt.io

```
// src/auth/interfaces/jwt-payload.interface.ts

export interface JwtPayload {
  id: string;
}
```

### 7 - Test your app

Test the protected /test route using postman, make sure you fail with an unauthorized error response before signing in. After you log in, use the accessToken in the /test route as an Authorisation Bearer header. Make sure you can access the protected /test route using the token and that you fail again once the token is expired (we set it to expire after 2 minutes for debugging purposes...)
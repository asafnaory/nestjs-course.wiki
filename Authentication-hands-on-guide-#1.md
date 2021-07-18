### 1 - install dependencies

Let's start by installing some dependencies necessary for hashing passwords

```
# for hashing passwords (bcrypt is a lib to help you hash passwords.)
npm i bcryptjs 
npm i -D @types/bcryptjs 
```

### 2 - Create the Auth Module

Let's generate the auth module along with its elements
```
# Generate Auth Module
nest g mo auth

# Controller
nest g co auth --no-spec

# Service
nest g s auth --no-spec

# dto class
nest g cl auth/dto/auth-credentials.dto --no-spec
```
### 3 - DB memory service
```
# Service
nest g s db/db --no-spec

// src/db/db.service.ts

import { Injectable } from '@nestjs/common';
import { find }from 'lodash';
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
    return Promise.resolve(find(this.db, ['email', email]));
  }

  async getUserById(id: string): Promise<User | undefined> {
    return Promise.resolve(find(this.db, ['id', id]));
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
### 4 - Auth module

Add db.service into auth module
```
import { Module } from '@nestjs/common';
import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { DbService } from '../db/db.service';

@Module({
  controllers: [AuthController],
  providers: [AuthService, DbService]
})
export class AuthModule {}
```
### 5 - Credentials dto

Write the auth-credentials dto we will use in the /signin and /signup routes

```
// src/auth/dto/auth-credentials.dto.ts

import { IsEmail, Matches, MaxLength, MinLength } from 'class-validator';

export class AuthCredentialsDto {
  @MinLength(8)
  @MaxLength(50)
  @IsEmail()
  readonly email: string;

  @MinLength(8)
  @MaxLength(20)
  @Matches(/((?=.*\\d)|(?=.*\\W+))(?![.\\n])(?=.*[A-Z])(?=.*[a-z]).*$/, {
    // Passwords needs at least 1 upper case letter, 
    // 1 lowercase letter, 1 number or special character
    message: `Please use a strong Password`,
  })
  readonly password: string;
}

```
### 7 - Interface User
```
// src/auth/interfaces/user.interface.ts
export interface User {
  email: string;
  password: string;
  id?: string;
}
```
### 6 - Auth Controller
```
import { Body, Controller, HttpCode, Post } from '@nestjs/common';
import { AuthService } from './auth.service';
import { AuthCredentialsDto } from './dto/auth-credentials.dto';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Post('/signup')
  async signup(@Body() dto: AuthCredentialsDto) {
    // console.log({ dto });
    return this.authService.signup(dto);
  }

  @Post('/signin')
  @HttpCode(200)
  async signin(@Body() dto: AuthCredentialsDto) {
    // console.log({ dto });
    return this.authService.signin(dto);
  }
}

```

### 7 - Auth Service
```
import {
  ConflictException,
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';
import { AuthCredentialsDto } from './dto/auth-credentials.dto';
// bcrypt is a password-hashing function
import * as bcrypt from 'bcryptjs';
import { DbService } from '../db/db.service';
import { User } from './interfaces/user.interface';

@Injectable()
export class AuthService {
  constructor(private readonly dbService: DbService) {}

  async signup(dto: AuthCredentialsDto): Promise<User> {
    const { email, password } = dto;

    const user = await this.dbService.getUserByEmail(email);
    if (user) {
      // user already exists
      throw new ConflictException('User with that email already exists');
    }

    // generate a salt and hash on separate function calls
    const salt = await bcrypt.genSalt();
    const hashedPassword = await bcrypt.hash(password, salt);
    console.log({ salt, hashedPassword });

    return await this.dbService.createUser({
      email,
      password: hashedPassword,
    });
  }

  async signin(dto: AuthCredentialsDto): Promise<string> {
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

    return 'OK';
  }
}

```

### 8 - Test your code

Test the signup and signin routes in Postman
Import postman collection from file: 
https://github.com/asafnaory/nestjs-course/blob/main/jwt/link_for_postman_collection.md


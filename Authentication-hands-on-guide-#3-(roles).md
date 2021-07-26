### 1 - Before you start...
For this session uses the previous guide (Editing Authentication hands on guide #2 (jwt)) and proceed to the following chanages

### 2 - Modify DTO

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
  readonly role: 'user' | 'admin';
}
```

### 3 - Add enum Roles
```
// src/auth/interfaces/roles.enums.ts

export enum UserRole {
  ADMIN = 'admin',
  USER = 'user',
}
```

### 4 - Modify user interface

```
// src/auth/interfaces/user.interface.ts

import { UserRole } from './roles.enum';

export interface User {
  email: string;
  password: string;
  roles: UserRole;
  id?: string;
}
```

### 5 - Add roles decorator
```
// src/auth/decorators/roles.decorator.ts
import { SetMetadata } from '@nestjs/common';
import { UserRole } from '../interfaces/roles.enum';

export const ROLES_KEY = 'roles';
export const Roles = (...roles: UserRole[]) => SetMetadata(ROLES_KEY, roles); // fetch from decorator an array of values
```

### 6 - Add jwt guard (optional - just to understand how the first haurd JwtAuthGuard is implemented by Passport)
```
// src/auth/guards/jwt-auth.guard.ts

import { ExecutionContext, Injectable, UnauthorizedException } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
	canActivate(context: ExecutionContext) {
	  // Add your custom authentication logic here
	  // for example, call super.logIn(request) to establish a session.
	  return super.canActivate(context);
	}
  
	handleRequest(err, user, info) {
	  // You can throw an exception based on either "info" or "err" arguments
	  if (err || !user) {
		throw err || new UnauthorizedException();
	  }
	  return user;
	}
}
/**
 * we're applying the AuthGuard that the @nestjs/passport module has automatically provisioned
 * for us when we configured the passport-jwt module. This Guard is referenced by its default name, jwt
 */
```

### 7 - Add Roles guard

```
// src/auth/guards/roles.guard.ts
import { Reflector } from '@nestjs/core';
import { ROLES_KEY } from '../decorators/roles.decorator';
import { UserRole } from '../interfaces/roles.enum';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<UserRole[]>(
      ROLES_KEY,
      [context.getHandler(), context.getClass()],
    );

    console.log('RolesGuard required by route:', { requiredRoles });

    if (!requiredRoles) {
      return true;
    }
    const request = context.switchToHttp().getRequest();
    const { user } = request;
    console.log("User's request", { user });
    console.log('RolesGuard, user.roles:', user?.[ROLES_KEY]);
    const result = requiredRoles.some(role =>
      user?.[ROLES_KEY]?.includes(role),
    );
    console.log(`DEBUG guard: ${result}`);
    return result;
  }
}
```

### 8 - Modify controller and add new decorators
```
// src/auth/auth.controller.ts
import {
  Body,
  Controller,
  Get,
  HttpCode,
  Post,
  Req,
  UseGuards,
} from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';
import { DbService } from 'src/db/db.service';
import { AuthService } from './auth.service';
import { AuthCredentialsDto } from './dto/auth-credentials.dto';
import { JwtAuthGuard } from './guards/jwt-auth.guard';
import { Roles } from './decorators/roles.decorator';
import { UserRole } from './interfaces/roles.enum';
import { RolesGuard } from './guards/roles.guard';

@Controller('auth')
export class AuthController {
  constructor(
    private readonly authService: AuthService,
    private readonly dbService: DbService,
  ) {}

  @Post('/signup')
  async signup(@Body() dto: AuthCredentialsDto): Promise<string> {
    console.log({ dto });
    return this.authService.signup(dto);
  }

  @Post('/signin')
  @HttpCode(200)
  async signin(
    @Body() dto: AuthCredentialsDto,
  ): Promise<{ accessToken: string }> {
    console.log({ dto });
    return this.authService.signin(dto);
  }

  @Get('/user')
  @UseGuards(AuthGuard(), RolesGuard) // AuthGuard() is the default of AuthGuard('jwt')
  @Roles(UserRole.USER)
  getUser(@Req() req, @Body('role') role: UserRole) {
    console.log(`/user - ${JSON.stringify(req.user)}`);
    console.log({ role });
    return req.user;
  }

  @Get('/users')
  @UseGuards(AuthGuard(), RolesGuard) // AuthGuard() is the default of AuthGuard('jwt')
  @Roles(UserRole.ADMIN)
  getAllUsers(@Body('role') role: UserRole) {
    console.log({ role });
    return this.dbService.getAllUsers();
  }
}
```


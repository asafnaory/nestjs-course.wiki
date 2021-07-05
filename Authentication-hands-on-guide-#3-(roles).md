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

### 3 - jwt strategy

```

```


### 4 - Update Auth module
```

```

### 5 - Update Auth Controller
```

```

### 6 - Update Auth Service
```

```

```

### 7 - Test your app


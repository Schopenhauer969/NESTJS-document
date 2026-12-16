<p align="center">
  <img src="https://img.shields.io/badge/NestJS-Learning%20Guide-ea2845?logo=nestjs&logoColor=white" alt="NestJS Learning Guide">
  <img src="https://img.shields.io/badge/TypeScript-Strict-blue?logo=typescript&logoColor=white" alt="TypeScript Strict">
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Advanced-success" alt="Beginner to Advanced">
  <img src="https://img.shields.io/badge/Examples-REST%20API-orange" alt="REST API Examples">
</p>

<h1 align="center">NestJS Complete Learning Guide</h1>

<p align="center">
  Beginner to Advanced · Clear Explanations · Practical TypeScript · GitHub Ready
</p>

> Version-sensitive setup notes checked against the official NestJS documentation on December 16, 2026. Recheck the linked official docs when starting a new project because Node.js and package requirements can change.

---

## Table of Contents

- [1. Introduction to NestJS](#1-introduction-to-nestjs)
- [2. Prerequisites](#2-prerequisites)
- [3. Install and Create a Project](#3-install-and-create-a-project)
- [4. Understand the Project Structure](#4-understand-the-project-structure)
- [5. Run Your First Application](#5-run-your-first-application)
- [6. Core Architecture](#6-core-architecture)
- [7. Build a Complete Tasks REST API](#7-build-a-complete-tasks-rest-api)
- [8. Understand the NestJS Request Lifecycle](#8-understand-the-nestjs-request-lifecycle)
- [9. Middleware](#9-middleware)
- [10. Pipes and Validation](#10-pipes-and-validation)
- [11. Exception Handling](#11-exception-handling)
- [12. Guards and Role-Based Authorization](#12-guards-and-role-based-authorization)
- [13. Interceptors](#13-interceptors)
- [14. Custom Decorators](#14-custom-decorators)
- [15. Environment Configuration](#15-environment-configuration)
- [16. Database Integration with PostgreSQL and TypeORM](#16-database-integration-with-postgresql-and-typeorm)
- [17. Authentication with JWT](#17-authentication-with-jwt)
- [18. API Documentation with Swagger](#18-api-documentation-with-swagger)
- [19. CORS and Security](#19-cors-and-security)
- [20. API Versioning](#20-api-versioning)
- [21. Unit Testing](#21-unit-testing)
- [22. Advanced NestJS Concepts](#22-advanced-nestjs-concepts)
- [23. Build and Production](#23-build-and-production)
- [24. Common Commands](#24-common-commands)
- [25. Best Practices](#25-best-practices)
- [26. Learning Roadmap](#26-learning-roadmap)
- [27. Official Resources](#27-official-resources)

---

## 1. Introduction to NestJS

**NestJS** is a framework for building server-side applications with Node.js. It is built with TypeScript and uses decorators, dependency injection, modules, and a clear application architecture.

NestJS is commonly used to build:

- REST APIs and backend services.
- GraphQL APIs.
- Authentication and authorization systems.
- Real-time applications with WebSockets.
- Microservices and distributed systems.
- Enterprise applications with multiple modules and teams.

### 1.1 Why use NestJS?

| Feature | Explanation |
|---|---|
| TypeScript | Provides static types and editor support. |
| Modules | Organize an application into focused features. |
| Controllers | Receive HTTP requests and return responses. |
| Providers | Hold business logic and reusable services. |
| Dependency injection | Lets Nest create and connect application dependencies. |
| Pipes | Validate and transform incoming data. |
| Guards | Decide whether a request is allowed to continue. |
| Interceptors | Run logic before and after a route handler. |
| Exception filters | Control how unhandled exceptions are returned. |
| Testing support | Provides utilities for unit and end-to-end tests. |

### 1.2 NestJS and Express

NestJS is not a replacement for Node.js. It is an application framework that runs on Node.js. By default, Nest uses the Express platform adapter. It can also use Fastify or the Node.js HTTP adapter.

Express is intentionally minimal. NestJS adds a more structured architecture on top of an HTTP platform, including dependency injection, modules, decorators, and common application patterns.

### 1.3 How a NestJS application is organized

A typical request moves through the application like this:

```text
Client
  |
  v
Middleware
  |
  v
Guards
  |
  v
Interceptors (before handler)
  |
  v
Pipes
  |
  v
Controller
  |
  v
Service / Provider
  |
  v
Database or another external service
  |
  v
Interceptors (after handler)
  |
  v
HTTP Response
```

Exception filters handle exceptions that travel out of the request-handling pipeline.

---

## 2. Prerequisites

Before learning NestJS, install the following tools:

| Tool | Purpose |
|---|---|
| Node.js | Runs JavaScript outside the browser. |
| npm | Installs and manages packages. |
| TypeScript | Adds static typing to JavaScript. |
| Visual Studio Code | Recommended code editor. |
| Git | Tracks project changes. |
| Postman, Insomnia, or `curl` | Tests HTTP endpoints. |

### 2.1 Node.js version

The current NestJS first-steps documentation says that running a Nest application requires Node.js **20.19 or later**, or **22.12 or later** on the Node.js 22 line. The Nest CLI generators such as `nest new` and `nest generate` require **22.22.3 or later on the 22 line, 24.15 or later on the 24 line, or 26 or later**.

For a new project, use the latest active Node.js LTS release that satisfies the CLI requirement. Check your installed versions:

```bash
node --version
npm --version
```

If the output is too old, install a supported Node.js release from the official Node.js website.

---

## 3. Install and Create a Project

### 3.1 Install the NestJS CLI

```bash
npm install --global @nestjs/cli
```

Check that the CLI is available:

```bash
nest --version
```

### 3.2 Create a project

This guide uses the CommonJS project option so the examples can use straightforward TypeScript imports without ESM file extensions. The Nest CLI also supports ESM.

```bash
nest new nestjs-learning --type cjs --package-manager npm
```

Move into the project directory:

```bash
cd nestjs-learning
```

### 3.3 Start the development server

```bash
npm run start:dev
```

Open this address in your browser:

```text
http://localhost:3000
```

The starter application should return a simple response.

### 3.4 Generate application files with the CLI

The CLI can generate common NestJS building blocks:

```bash
nest generate module tasks
nest generate controller tasks
nest generate service tasks
```

Short forms are also available:

```bash
nest g mo tasks
nest g co tasks
nest g s tasks
```

Use `nest generate --help` to see the generators available in the installed CLI version.

---

## 4. Understand the Project Structure

A newly generated project has a structure similar to this. Exact supporting files can differ by Nest CLI version and selected module system.

```text
nestjs-learning/
├── src/
│   ├── app.controller.ts
│   ├── app.controller.spec.ts
│   ├── app.module.ts
│   ├── app.service.ts
│   └── main.ts
├── test/
│   ├── app.e2e-spec.ts
│   └── jest-e2e.json
├── package.json
├── tsconfig.json
└── nest-cli.json
```

| File | Responsibility |
|---|---|
| `main.ts` | Starts the NestJS application. |
| `app.module.ts` | Root module of the application. |
| `app.controller.ts` | Handles the starter HTTP route. |
| `app.service.ts` | Contains the starter service logic. |
| `*.spec.ts` | Contains tests. |
| `package.json` | Stores dependencies and npm scripts. |
| `tsconfig.json` | Configures TypeScript. |
| `nest-cli.json` | Configures the Nest CLI. |

As an application grows, organize code by feature rather than putting every controller and service in one folder.

---

## 5. Run Your First Application

### 5.1 The entry file: `src/main.ts`

`NestFactory.create()` creates the Nest application. `listen()` starts its HTTP server.

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap(): Promise<void> {
  const app = await NestFactory.create(AppModule);
  await app.listen(3000);
}

void bootstrap();
```

### 5.2 The root module: `src/app.module.ts`

A module groups related controllers and providers. Every NestJS application has at least one root module.

```typescript
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';

@Module({
  imports: [],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

### 5.3 A controller: `src/app.controller.ts`

A controller defines routes and handles incoming requests.

```typescript
import { Controller, Get } from '@nestjs/common';
import { AppService } from './app.service';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get()
  getHello(): string {
    return this.appService.getHello();
  }
}
```

### 5.4 A service: `src/app.service.ts`

A service is a provider that contains business logic. The `@Injectable()` decorator allows Nest to manage it through dependency injection.

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class AppService {
  getHello(): string {
    return 'Hello from NestJS!';
  }
}
```

### 5.5 Test the route

```bash
curl http://localhost:3000
```

Expected response:

```text
Hello from NestJS!
```

---

## 6. Core Architecture

### 6.1 Modules

A module is a class decorated with `@Module()`. Its metadata tells Nest which controllers and providers belong to it and which other modules it needs.

The main module properties are:

| Property | Meaning |
|---|---|
| `imports` | Other modules whose exported providers are required. |
| `controllers` | Controllers created by this module. |
| `providers` | Services and other providers created by this module. |
| `exports` | Providers that other modules may use. |

Example:

```typescript
import { Module } from '@nestjs/common';
import { ProductsController } from './products.controller';
import { ProductsService } from './products.service';

@Module({
  controllers: [ProductsController],
  providers: [ProductsService],
  exports: [ProductsService],
})
export class ProductsModule {}
```

A module that imports `ProductsModule` can inject `ProductsService` because it is exported.

### 6.2 Controllers

Controllers map HTTP requests to application code. Common decorators include:

| Decorator | HTTP method |
|---|---|
| `@Get()` | GET |
| `@Post()` | POST |
| `@Put()` | PUT |
| `@Patch()` | PATCH |
| `@Delete()` | DELETE |

Example:

```typescript
import { Body, Controller, Get, Param, Post } from '@nestjs/common';

@Controller('products')
export class ProductsController {
  @Get()
  findAll(): string[] {
    return ['Keyboard', 'Mouse'];
  }

  @Get(':id')
  findOne(@Param('id') id: string): string {
    return `Product ID: ${id}`;
  }

  @Post()
  create(@Body() body: { name: string }): { name: string } {
    return { name: body.name };
  }
}
```

This is a small syntax example. In real applications, define DTO classes and validate request data instead of trusting an inline object type.

### 6.3 Providers and dependency injection

Dependency injection means that a class receives the objects it needs instead of constructing them itself. Nest creates and manages registered providers.

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class EmailService {
  sendWelcomeEmail(email: string): string {
    return `Welcome email queued for ${email}`;
  }
}
```

Inject the service into a controller:

```typescript
import { Controller, Post, Body } from '@nestjs/common';
import { EmailService } from './email.service';

@Controller('notifications')
export class NotificationsController {
  constructor(private readonly emailService: EmailService) {}

  @Post('welcome')
  sendWelcome(@Body('email') email: string): string {
    return this.emailService.sendWelcomeEmail(email);
  }
}
```

Register both classes in a module:

```typescript
import { Module } from '@nestjs/common';
import { EmailService } from './email.service';
import { NotificationsController } from './notifications.controller';

@Module({
  controllers: [NotificationsController],
  providers: [EmailService],
})
export class NotificationsModule {}
```

### 6.4 DTOs

A Data Transfer Object (DTO) describes the shape of data entering or leaving a part of an application. In NestJS, DTOs are commonly implemented as classes because runtime validation uses class metadata.

```typescript
export class CreateProductDto {
  name!: string;
  price!: number;
}
```

This class only describes the TypeScript shape. Add validation decorators and a `ValidationPipe` to validate actual HTTP input. TypeScript types alone do not validate data received over a network.

---

## 7. Build a Complete Tasks REST API

In this section, create a small CRUD API. The first version stores data in memory so that you can learn NestJS without configuring a database. The data will be lost when the server restarts. A later section replaces this storage with PostgreSQL and TypeORM.

### 7.1 Target project structure

Create these files:

```text
src/
├── main.ts
├── app.module.ts
└── tasks/
    ├── dto/
    │   ├── create-task.dto.ts
    │   └── update-task.dto.ts
    ├── task.interface.ts
    ├── tasks.controller.ts
    ├── tasks.module.ts
    └── tasks.service.ts
```

Install validation packages:

```bash
npm install class-validator class-transformer
```

### 7.2 Define the Task model

**File: `src/tasks/task.interface.ts`**

```typescript
export interface Task {
  id: string;
  title: string;
  description?: string | null;
  completed: boolean;
  createdAt: Date;
}
```

The interface describes the data used by the in-memory example. Interfaces are removed at runtime, so use DTO classes when you need decorator-based runtime validation.

### 7.3 Create the DTO for new tasks

**File: `src/tasks/dto/create-task.dto.ts`**

```typescript
import {
  IsString,
  MaxLength,
  MinLength,
  ValidateIf,
} from 'class-validator';

export class CreateTaskDto {
  @IsString()
  @MinLength(3)
  @MaxLength(120)
  title!: string;

  // The property may be omitted, but if supplied it must be a string.
  @ValidateIf((_object, value) => value !== undefined)
  @IsString()
  @MaxLength(500)
  description?: string;
}
```

### 7.4 Create the DTO for updates

**File: `src/tasks/dto/update-task.dto.ts`**

```typescript
import {
  IsBoolean,
  IsString,
  MaxLength,
  MinLength,
  ValidateIf,
} from 'class-validator';

export class UpdateTaskDto {
  @ValidateIf((_object, value) => value !== undefined)
  @IsString()
  @MinLength(3)
  @MaxLength(120)
  title?: string;

  @ValidateIf((_object, value) => value !== undefined)
  @IsString()
  @MaxLength(500)
  description?: string;

  @ValidateIf((_object, value) => value !== undefined)
  @IsBoolean()
  completed?: boolean;
}
```

`ValidateIf` makes a field optional when it is absent while still validating a value when it is supplied. This example rejects `null` for these fields instead of silently treating it as an omitted value.

### 7.5 Create the service

**File: `src/tasks/tasks.service.ts`**

```typescript
import {
  Injectable,
  NotFoundException,
} from '@nestjs/common';
import { randomUUID } from 'node:crypto';
import { CreateTaskDto } from './dto/create-task.dto';
import { UpdateTaskDto } from './dto/update-task.dto';
import { Task } from './task.interface';

@Injectable()
export class TasksService {
  private readonly tasks = new Map<string, Task>();

  async create(createTaskDto: CreateTaskDto): Promise<Task> {
    const task: Task = {
      id: randomUUID(),
      title: createTaskDto.title,
      description: createTaskDto.description,
      completed: false,
      createdAt: new Date(),
    };

    this.tasks.set(task.id, task);
    return task;
  }

  async findAll(): Promise<Task[]> {
    return Array.from(this.tasks.values());
  }

  async findOne(id: string): Promise<Task> {
    const task = this.tasks.get(id);

    if (!task) {
      throw new NotFoundException(`Task ${id} was not found`);
    }

    return task;
  }

  async update(id: string, updateTaskDto: UpdateTaskDto): Promise<Task> {
    const existingTask = await this.findOne(id);
    const updatedTask: Task = {
      ...existingTask,
      ...updateTaskDto,
    };

    this.tasks.set(id, updatedTask);
    return updatedTask;
  }

  async remove(id: string): Promise<void> {
    await this.findOne(id);
    this.tasks.delete(id);
  }
}
```

The service owns the business logic and data access. The controller should not need to know how a task is stored.

### 7.6 Create the controller

**File: `src/tasks/tasks.controller.ts`**

```typescript
import {
  Body,
  Controller,
  Delete,
  Get,
  HttpCode,
  HttpStatus,
  Param,
  ParseUUIDPipe,
  Patch,
  Post,
} from '@nestjs/common';
import { CreateTaskDto } from './dto/create-task.dto';
import { UpdateTaskDto } from './dto/update-task.dto';
import { Task } from './task.interface';
import { TasksService } from './tasks.service';

@Controller('tasks')
export class TasksController {
  constructor(private readonly tasksService: TasksService) {}

  @Post()
  create(@Body() createTaskDto: CreateTaskDto): Promise<Task> {
    return this.tasksService.create(createTaskDto);
  }

  @Get()
  findAll(): Promise<Task[]> {
    return this.tasksService.findAll();
  }

  @Get(':id')
  findOne(@Param('id', ParseUUIDPipe) id: string): Promise<Task> {
    return this.tasksService.findOne(id);
  }

  @Patch(':id')
  update(
    @Param('id', ParseUUIDPipe) id: string,
    @Body() updateTaskDto: UpdateTaskDto,
  ): Promise<Task> {
    return this.tasksService.update(id, updateTaskDto);
  }

  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  remove(@Param('id', ParseUUIDPipe) id: string): Promise<void> {
    return this.tasksService.remove(id);
  }
}
```

`ParseUUIDPipe` checks that the route parameter is a valid UUID before the service is called.

### 7.7 Create the feature module

**File: `src/tasks/tasks.module.ts`**

```typescript
import { Module } from '@nestjs/common';
import { TasksController } from './tasks.controller';
import { TasksService } from './tasks.service';

@Module({
  controllers: [TasksController],
  providers: [TasksService],
  exports: [TasksService],
})
export class TasksModule {}
```

### 7.8 Register the feature module

**File: `src/app.module.ts`**

```typescript
import { Module } from '@nestjs/common';
import { TasksModule } from './tasks/tasks.module';

@Module({
  imports: [TasksModule],
})
export class AppModule {}
```

### 7.9 Add global validation and an API prefix

**File: `src/main.ts`**

```typescript
import { ValidationPipe } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap(): Promise<void> {
  const app = await NestFactory.create(AppModule);

  app.setGlobalPrefix('api');
  app.useGlobalPipes(
    new ValidationPipe({
      transform: true,
      whitelist: true,
      forbidNonWhitelisted: true,
    }),
  );

  await app.listen(3000);
}

void bootstrap();
```

Validation options:

- `transform: true` converts plain request objects into DTO instances and enables supported primitive conversions.
- `whitelist: true` removes properties that have no validation decorators.
- `forbidNonWhitelisted: true` returns an error when a request includes unknown properties instead of silently removing them.

### 7.10 Run the API

```bash
npm run start:dev
```

The API base URL is:

```text
http://localhost:3000/api
```

### 7.11 Test the CRUD endpoints

Create a task:

```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn NestJS","description":"Build my first REST API"}'
```

List tasks:

```bash
curl http://localhost:3000/api/tasks
```

Get one task. Replace the UUID with the ID returned by the create request:

```bash
curl http://localhost:3000/api/tasks/YOUR_TASK_UUID
```

Update a task:

```bash
curl -X PATCH http://localhost:3000/api/tasks/YOUR_TASK_UUID \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'
```

Delete a task:

```bash
curl -X DELETE http://localhost:3000/api/tasks/YOUR_TASK_UUID
```

The delete endpoint returns HTTP `204 No Content` when it succeeds.

### 7.12 HTTP status codes

| Status | Meaning | Typical use |
|---|---|---|
| `200` | OK | Successful GET or update. |
| `201` | Created | Resource created successfully. |
| `204` | No Content | Successful request with no response body. |
| `400` | Bad Request | Invalid input or request parameters. |
| `401` | Unauthorized | Authentication is missing or invalid. |
| `403` | Forbidden | User is authenticated but not allowed. |
| `404` | Not Found | Requested resource does not exist. |
| `409` | Conflict | Request conflicts with current data. |
| `500` | Internal Server Error | Unexpected server-side error. |

---

## 8. Understand the NestJS Request Lifecycle

The major request lifecycle components have different responsibilities. Use the correct component for the job.

| Component | Main responsibility | Example |
|---|---|---|
| Middleware | Runs before route handling, without route-handler context. | Request logging, simple request preprocessing. |
| Guard | Allows or rejects a request. | Authentication and authorization. |
| Interceptor | Wraps route execution before and after the handler. | Timing, response mapping, caching. |
| Pipe | Validates or transforms handler arguments. | DTO validation, parsing an ID. |
| Controller | Maps the request to an application operation. | `GET /tasks`. |
| Provider / Service | Implements business logic. | Create or update a task. |
| Exception filter | Shapes an unhandled exception response. | Consistent error format. |

A common mistake is putting all application logic inside controllers. Keep controllers small and move reusable business rules into providers.

---

## 9. Middleware

Middleware runs before a route handler. It can read the request and response objects and decide whether to call `next()`.

### 9.1 Create a request logger middleware

**File: `src/common/middleware/logger.middleware.ts`**

```typescript
import {
  Injectable,
  Logger,
  NestMiddleware,
} from '@nestjs/common';
import { NextFunction, Request, Response } from 'express';

@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  private readonly logger = new Logger(LoggerMiddleware.name);

  use(
    request: Request,
    response: Response,
    next: NextFunction,
  ): void {
    const startedAt = Date.now();

    response.on('finish', () => {
      this.logger.log(
        `${request.method} ${request.originalUrl} ${response.statusCode} ${Date.now() - startedAt}ms`,
      );
    });

    next();
  }
}
```

### 9.2 Register the middleware

**File: `src/app.module.ts`**

```typescript
import {
  MiddlewareConsumer,
  Module,
  NestModule,
} from '@nestjs/common';
import { TasksController } from './tasks/tasks.controller';
import { TasksModule } from './tasks/tasks.module';
import { LoggerMiddleware } from './common/middleware/logger.middleware';

@Module({
  imports: [TasksModule],
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer): void {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes(TasksController);
  }
}
```

This example uses Express request and response types because the default Nest platform adapter is Express. When using Fastify, use its corresponding request and reply types.

---

## 10. Pipes and Validation

A pipe runs before a controller method receives its arguments. Pipes are commonly used to validate input and convert values to the required type.

### 10.1 Built-in pipes

NestJS provides pipes such as:

- `ValidationPipe` — validates DTOs.
- `ParseIntPipe` — converts and validates an integer.
- `ParseBoolPipe` — converts and validates a boolean.
- `ParseUUIDPipe` — validates a UUID.
- `ParseArrayPipe` — parses and validates array input.

Example:

```typescript
import {
  Controller,
  Get,
  Param,
  ParseIntPipe,
  Query,
} from '@nestjs/common';

@Controller('reports')
export class ReportsController {
  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return { reportId: id };
  }

  @Get()
  findByPage(@Query('page', ParseIntPipe) page: number) {
    return { page };
  }
}
```

### 10.2 Create a custom pipe

**File: `src/common/pipes/trim.pipe.ts`**

```typescript
import {
  ArgumentMetadata,
  Injectable,
  PipeTransform,
} from '@nestjs/common';

@Injectable()
export class TrimPipe implements PipeTransform {
  transform(value: unknown, _metadata: ArgumentMetadata): unknown {
    if (typeof value === 'string') {
      return value.trim();
    }

    return value;
  }
}
```

Use it on a route parameter:

```typescript
import { Controller, Get, Param, UsePipes } from '@nestjs/common';
import { TrimPipe } from '../common/pipes/trim.pipe';

@Controller('search')
export class SearchController {
  @Get(':term')
  @UsePipes(TrimPipe)
  search(@Param('term') term: string) {
    return { term };
  }
}
```

For a real API, keep global DTO validation enabled. A custom trimming pipe does not replace input validation.

---

## 11. Exception Handling

NestJS has built-in HTTP exceptions. Prefer them over returning error-shaped objects from services.

Common exceptions include:

```typescript
import {
  BadRequestException,
  ConflictException,
  ForbiddenException,
  NotFoundException,
  UnauthorizedException,
} from '@nestjs/common';

throw new BadRequestException('The request is invalid');
throw new UnauthorizedException('Please sign in');
throw new ForbiddenException('You do not have permission');
throw new NotFoundException('The resource was not found');
throw new ConflictException('The resource already exists');
```

### 11.1 Create a custom exception filter

A filter can standardize the response returned for an exception. This HTTP example uses the Express adapter.

**File: `src/common/filters/http-exception.filter.ts`**

```typescript
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpException,
  HttpStatus,
  Logger,
} from '@nestjs/common';
import { Request, Response } from 'express';

@Catch()
export class HttpExceptionFilter implements ExceptionFilter {
  private readonly logger = new Logger(HttpExceptionFilter.name);

  catch(exception: unknown, host: ArgumentsHost): void {
    const context = host.switchToHttp();
    const response = context.getResponse<Response>();
    const request = context.getRequest<Request>();

    const status = exception instanceof HttpException
      ? exception.getStatus()
      : HttpStatus.INTERNAL_SERVER_ERROR;

    const message = exception instanceof HttpException
      ? exception.getResponse()
      : 'Internal server error';

    if (!(exception instanceof HttpException)) {
      this.logger.error(
        'Unexpected exception',
        exception instanceof Error ? exception.stack : String(exception),
      );
    }

    response.status(status).json({
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
      message,
    });
  }
}
```

Register it globally in `main.ts`:

```typescript
app.useGlobalFilters(new HttpExceptionFilter());
```

Import the filter at the top of `main.ts`:

```typescript
import { HttpExceptionFilter } from './common/filters/http-exception.filter';
```

Do not expose stack traces, database errors, secret values, or internal implementation details in production responses. If you use Fastify instead of Express, adapt the response type and methods accordingly.

---

## 12. Guards and Role-Based Authorization

A guard decides whether a request is allowed to reach a route handler. Guards are often used for authentication and authorization.

### 12.1 Create a roles decorator

**File: `src/common/decorators/roles.decorator.ts`**

```typescript
import { SetMetadata } from '@nestjs/common';

export const ROLES_KEY = 'roles';
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);
```

### 12.2 Create a roles guard

**File: `src/common/guards/roles.guard.ts`**

```typescript
import {
  CanActivate,
  ExecutionContext,
  Injectable,
} from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { ROLES_KEY } from '../decorators/roles.decorator';

interface AuthenticatedRequest {
  user?: {
    roles?: string[];
  };
}

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>(
      ROLES_KEY,
      [context.getHandler(), context.getClass()],
    );

    if (!requiredRoles || requiredRoles.length === 0) {
      return true;
    }

    const request = context
      .switchToHttp()
      .getRequest<AuthenticatedRequest>();

    const userRoles = request.user?.roles ?? [];

    // This example allows access when the user has at least one required role.
    return requiredRoles.some((role) => userRoles.includes(role));
  }
}
```

### 12.3 Apply the guard

Register `RolesGuard` in the feature module that uses it, then apply the authentication guard before the roles guard:

```typescript
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('admin')
@Delete(':id')
remove(@Param('id', ParseUUIDPipe) id: string): Promise<void> {
  return this.tasksService.remove(id);
}
```

This example assumes the authentication guard has already verified the token and attached a trusted `user` object to the request. Never accept a user's role directly from an untrusted request body.

To use this on the Tasks feature, import `AuthModule` and register `RolesGuard` in `TasksModule`:

```typescript
import { Module } from '@nestjs/common';
import { AuthModule } from '../auth/auth.module';
import { RolesGuard } from '../common/guards/roles.guard';
import { TasksController } from './tasks.controller';
import { TasksService } from './tasks.service';

@Module({
  imports: [AuthModule],
  controllers: [TasksController],
  providers: [TasksService, RolesGuard],
})
export class TasksModule {}
```

Then add these imports to `tasks.controller.ts` and apply both guards to the protected route:

```typescript
import { UseGuards } from '@nestjs/common';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';
import { Roles } from '../common/decorators/roles.decorator';
import { RolesGuard } from '../common/guards/roles.guard';
```

```typescript
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles('admin')
@Delete(':id')
@HttpCode(HttpStatus.NO_CONTENT)
remove(@Param('id', ParseUUIDPipe) id: string): Promise<void> {
  return this.tasksService.remove(id);
}
```

The `AuthModule` exports `JwtAuthGuard`, making it available to the feature module. This role example assumes the authenticated token contains a server-issued `roles` claim. In production, consider how role changes take effect before a token expires.

---

## 13. Interceptors

An interceptor can run code before and after a route handler. It is useful for logging, response mapping, measuring execution time, and caching.

### 13.1 Create a timing interceptor

**File: `src/common/interceptors/timing.interceptor.ts`**

```typescript
import {
  CallHandler,
  ExecutionContext,
  Injectable,
  NestInterceptor,
} from '@nestjs/common';
import { Observable, tap } from 'rxjs';

@Injectable()
export class TimingInterceptor implements NestInterceptor {
  intercept(
    _context: ExecutionContext,
    next: CallHandler,
  ): Observable<unknown> {
    const startedAt = Date.now();

    return next.handle().pipe(
      tap(() => {
        const duration = Date.now() - startedAt;
        console.log(`Request handler completed in ${duration}ms`);
      }),
    );
  }
}
```

### 13.2 Apply an interceptor

```typescript
import { Controller, Get, UseInterceptors } from '@nestjs/common';
import { TimingInterceptor } from '../common/interceptors/timing.interceptor';

@Controller('statistics')
@UseInterceptors(TimingInterceptor)
export class StatisticsController {
  @Get()
  getStatistics() {
    return { activeUsers: 120, totalOrders: 850 };
  }
}
```

For production logging, prefer Nest's `Logger` or a structured logging library instead of using `console.log()` throughout the application.

---

## 14. Custom Decorators

Custom decorators help reuse request metadata and reduce repeated code in controllers.

The authentication section later in this guide creates a `@CurrentUser()` decorator to read the authenticated user from the request.

A simple custom parameter decorator looks like this:

```typescript
import {
  createParamDecorator,
  ExecutionContext,
} from '@nestjs/common';

export const ClientIp = createParamDecorator(
  (_data: unknown, context: ExecutionContext): string => {
    const request = context.switchToHttp().getRequest<{ ip: string }>();
    return request.ip;
  },
);
```

Use it in a controller:

```typescript
@Get('request-info')
getRequestInfo(@ClientIp() ip: string) {
  return { ip };
}
```

Do not use a custom decorator as a substitute for authentication or authorization checks. It should only read information that has already been safely established.

---

## 15. Environment Configuration

Do not hard-code database passwords, JWT secrets, API keys, or other environment-specific values in source code.

### 15.1 Install the configuration package and Zod

```bash
npm install @nestjs/config zod
```

### 15.2 Create an environment example file

**File: `.env.example`**

```dotenv
NODE_ENV=development
PORT=3000
JWT_SECRET=replace-this-with-a-random-secret-of-at-least-32-characters
CORS_ORIGIN=http://localhost:5173
# DATABASE_URL=postgresql://postgres:password@localhost:5432/nest_learning
```

Copy it to `.env` and replace the example JWT secret with a private random value. For example, on systems with OpenSSL:

```bash
openssl rand -base64 48
```

Never commit your real `.env` file.

### 15.3 Update `.gitignore`

Add these entries to the project's `.gitignore` file:

```gitignore
node_modules/
dist/
coverage/
.env
.env.*
!.env.example
```

### 15.4 Configure environment validation

**File: `src/app.module.ts`**

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { z } from 'zod';
import { TasksModule } from './tasks/tasks.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      validationSchema: z.object({
        NODE_ENV: z
          .enum(['development', 'production', 'test'])
          .default('development'),
        PORT: z.coerce.number().int().min(1).max(65535).default(3000),
        JWT_SECRET: z.string().min(32),
        CORS_ORIGIN: z.string().url().default('http://localhost:5173'),
        DATABASE_URL: z.string().url().optional(),
      }),
    }),
    TasksModule,
  ],
})
export class AppModule {}
```

The application fails during startup if a required variable is missing or invalid. Environment values arrive as strings, so `z.coerce.number()` converts the port value to a number.

### 15.5 Read configuration values

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class ApplicationInfoService {
  constructor(private readonly configService: ConfigService) {}

  getPort(): number {
    return this.configService.get<number>('PORT', 3000);
  }

  getEnvironment(): string {
    return this.configService.get<string>('NODE_ENV', 'development');
  }
}
```

Update `main.ts` to read the port from `ConfigService`:

```typescript
import { ValidationPipe } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { ConfigService } from '@nestjs/config';
import { AppModule } from './app.module';

async function bootstrap(): Promise<void> {
  const app = await NestFactory.create(AppModule);

  app.setGlobalPrefix('api');
  app.useGlobalPipes(
    new ValidationPipe({
      transform: true,
      whitelist: true,
      forbidNonWhitelisted: true,
    }),
  );

  const configService = app.get(ConfigService);
  const port = configService.get<number>('PORT', 3000);

  await app.listen(port);
}

void bootstrap();
```

---

## 16. Database Integration with PostgreSQL and TypeORM

NestJS does not require one specific database or ORM. You can use TypeORM, Prisma, Drizzle, Mongoose, or a database driver directly. This section demonstrates PostgreSQL with TypeORM.

### 16.1 Install the packages

```bash
npm install @nestjs/typeorm typeorm pg
```

Make sure PostgreSQL is running and add a real connection string to your local `.env` file:

```dotenv
DATABASE_URL=postgresql://postgres:your_password@localhost:5432/nest_learning
```

Create the `nest_learning` database before starting the application.

### 16.2 Create a database entity

**File: `src/tasks/task.entity.ts`**

```typescript
import {
  Column,
  CreateDateColumn,
  Entity,
  PrimaryGeneratedColumn,
  UpdateDateColumn,
} from 'typeorm';

@Entity('tasks')
export class TaskEntity {
  @PrimaryGeneratedColumn('uuid')
  id!: string;

  @Column({ length: 120 })
  title!: string;

  @Column({ type: 'text', nullable: true })
  description?: string | null;

  @Column({ default: false })
  completed = false;

  @CreateDateColumn()
  createdAt!: Date;

  @UpdateDateColumn()
  updatedAt!: Date;
}
```

An entity maps a TypeScript class to a database table.

### 16.3 Configure TypeORM

Add `TypeOrmModule.forRootAsync()` to the root module. The asynchronous form lets Nest inject `ConfigService` safely.

**File: `src/app.module.ts`**

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';
import { z } from 'zod';
import { TasksModule } from './tasks/tasks.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      validationSchema: z.object({
        NODE_ENV: z
          .enum(['development', 'production', 'test'])
          .default('development'),
        PORT: z.coerce.number().int().min(1).max(65535).default(3000),
        JWT_SECRET: z.string().min(32),
        CORS_ORIGIN: z.string().url().default('http://localhost:5173'),
        DATABASE_URL: z.string().url(),
      }),
    }),
    TypeOrmModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => ({
        type: 'postgres' as const,
        url: configService.getOrThrow<string>('DATABASE_URL'),
        autoLoadEntities: true,
        synchronize: false,
      }),
    }),
    TasksModule,
  ],
})
export class AppModule {}
```

`synchronize: false` is intentional. Do not use automatic schema synchronization as a production migration strategy. Use reviewed database migrations for schema changes.

### 16.4 Register the entity in the feature module

**File: `src/tasks/tasks.module.ts`**

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { TaskEntity } from './task.entity';
import { TasksController } from './tasks.controller';
import { TasksService } from './tasks.service';

@Module({
  imports: [TypeOrmModule.forFeature([TaskEntity])],
  controllers: [TasksController],
  providers: [TasksService],
  exports: [TasksService],
})
export class TasksModule {}
```

### 16.5 Replace the in-memory service with a repository service

Replace the previous `src/tasks/tasks.service.ts` with this database-backed version. Keep the controller and DTO files from the CRUD section.

**File: `src/tasks/tasks.service.ts`**

```typescript
import {
  Injectable,
  NotFoundException,
} from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { CreateTaskDto } from './dto/create-task.dto';
import { UpdateTaskDto } from './dto/update-task.dto';
import { TaskEntity } from './task.entity';

@Injectable()
export class TasksService {
  constructor(
    @InjectRepository(TaskEntity)
    private readonly tasksRepository: Repository<TaskEntity>,
  ) {}

  async create(createTaskDto: CreateTaskDto): Promise<TaskEntity> {
    const task = this.tasksRepository.create(createTaskDto);
    return this.tasksRepository.save(task);
  }

  findAll(): Promise<TaskEntity[]> {
    return this.tasksRepository.find({
      order: { createdAt: 'DESC' },
    });
  }

  async findOne(id: string): Promise<TaskEntity> {
    const task = await this.tasksRepository.findOneBy({ id });

    if (!task) {
      throw new NotFoundException(`Task ${id} was not found`);
    }

    return task;
  }

  async update(
    id: string,
    updateTaskDto: UpdateTaskDto,
  ): Promise<TaskEntity> {
    const task = await this.findOne(id);
    Object.assign(task, updateTaskDto);
    return this.tasksRepository.save(task);
  }

  async remove(id: string): Promise<void> {
    const task = await this.findOne(id);
    await this.tasksRepository.remove(task);
  }
}
```

The controller still calls the same service methods. This is one benefit of separating HTTP handling from data-access implementation.

### 16.6 Database best practices

- Use migrations to change database schemas.
- Keep credentials in environment variables or a secrets manager.
- Add indexes for frequently queried columns when justified by query patterns.
- Use transactions when a group of database changes must succeed or fail together.
- Validate input before writing to the database.
- Avoid returning password hashes, private tokens, or internal database fields from API responses.
- Use pagination for endpoints that can return large collections.

### 16.7 Other database choices

| Technology | Typical use |
|---|---|
| Prisma | Type-safe database client generated from a schema. |
| Drizzle | TypeScript-first SQL query builder and ORM. |
| Mongoose | MongoDB object modeling. |
| TypeORM | Entity and repository patterns across supported databases. |

Use the official NestJS database guides for the latest setup and migration instructions for your selected tool.

---

## 17. Authentication with JWT

Authentication answers **who the user is**. Authorization answers **what the user is allowed to do**.

This teaching example uses a short-lived JWT access token and bcrypt password hashing. The user store is intentionally in memory to keep the example focused; it is not persistent and must be replaced with a database-backed user repository before production use.

### 17.1 Install packages

```bash
npm install @nestjs/jwt bcrypt
npm install --save-dev @types/bcrypt
```

### 17.2 Create authentication DTOs

**File: `src/auth/dto/register.dto.ts`**

```typescript
import { IsEmail, IsString, MaxLength, MinLength } from 'class-validator';

export class RegisterDto {
  @IsEmail()
  email!: string;

  @IsString()
  @MinLength(12)
  @MaxLength(100)
  password!: string;
}
```

**File: `src/auth/dto/login.dto.ts`**

```typescript
import { IsEmail, IsString, MaxLength, MinLength } from 'class-validator';

export class LoginDto {
  @IsEmail()
  email!: string;

  @IsString()
  @MinLength(1)
  @MaxLength(100)
  password!: string;
}
```

### 17.3 Define the user and token types

**File: `src/auth/user.interface.ts`**

```typescript
export interface UserRecord {
  id: string;
  email: string;
  passwordHash: string;
  roles: string[];
  createdAt: Date;
}
```

**File: `src/auth/access-token-payload.interface.ts`**

```typescript
export interface AccessTokenPayload {
  sub: string;
  email: string;
  roles: string[];
}
```

### 17.4 Create a teaching user store

**File: `src/auth/users.service.ts`**

```typescript
import { Injectable } from '@nestjs/common';
import { randomUUID } from 'node:crypto';
import { UserRecord } from './user.interface';

@Injectable()
export class UsersService {
  private readonly users = new Map<string, UserRecord>();

  findByEmail(email: string): UserRecord | undefined {
    const normalizedEmail = email.trim().toLowerCase();

    return Array.from(this.users.values()).find(
      (user) => user.email === normalizedEmail,
    );
  }

  create(email: string, passwordHash: string): UserRecord {
    const user: UserRecord = {
      id: randomUUID(),
      email: email.trim().toLowerCase(),
      passwordHash,
      roles: ['user'],
      createdAt: new Date(),
    };

    this.users.set(user.id, user);
    return user;
  }
}
```

In a real database, enforce a unique constraint on the normalized email column. A separate check followed by an insert can race when multiple requests arrive at the same time.

### 17.5 Create the authentication service

**File: `src/auth/auth.service.ts`**

```typescript
import {
  ConflictException,
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import * as bcrypt from 'bcrypt';
import { LoginDto } from './dto/login.dto';
import { RegisterDto } from './dto/register.dto';
import { AccessTokenPayload } from './access-token-payload.interface';
import { UsersService } from './users.service';
import { UserRecord } from './user.interface';

@Injectable()
export class AuthService {
  constructor(
    private readonly usersService: UsersService,
    private readonly jwtService: JwtService,
  ) {}

  async register(dto: RegisterDto): Promise<{ accessToken: string }> {
    const existingUser = this.usersService.findByEmail(dto.email);

    if (existingUser) {
      throw new ConflictException('Email is already registered');
    }

    const passwordHash = await bcrypt.hash(dto.password, 12);
    const user = this.usersService.create(dto.email, passwordHash);

    return this.createAccessToken(user);
  }

  async login(dto: LoginDto): Promise<{ accessToken: string }> {
    const user = this.usersService.findByEmail(dto.email);

    if (!user) {
      throw new UnauthorizedException('Invalid email or password');
    }

    const passwordMatches = await bcrypt.compare(
      dto.password,
      user.passwordHash,
    );

    if (!passwordMatches) {
      throw new UnauthorizedException('Invalid email or password');
    }

    return this.createAccessToken(user);
  }

  private async createAccessToken(
    user: UserRecord,
  ): Promise<{ accessToken: string }> {
    const payload: AccessTokenPayload = {
      sub: user.id,
      email: user.email,
      roles: user.roles,
    };

    return {
      accessToken: await this.jwtService.signAsync(payload),
    };
  }
}
```

### 17.6 Create the JWT authentication guard

**File: `src/auth/jwt-auth.guard.ts`**

```typescript
import {
  CanActivate,
  ExecutionContext,
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { AccessTokenPayload } from './access-token-payload.interface';

interface AuthenticatedRequest {
  headers: {
    authorization?: string;
  };
  user?: AccessTokenPayload;
}

@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private readonly jwtService: JwtService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context
      .switchToHttp()
      .getRequest<AuthenticatedRequest>();

    const authorization = request.headers.authorization;
    const [scheme, token] = authorization?.split(' ') ?? [];

    if (scheme !== 'Bearer' || !token) {
      throw new UnauthorizedException('Bearer token is required');
    }

    try {
      request.user = await this.jwtService.verifyAsync<AccessTokenPayload>(token);
      return true;
    } catch {
      throw new UnauthorizedException('Invalid or expired token');
    }
  }
}
```

### 17.7 Create a current-user decorator

**File: `src/auth/current-user.decorator.ts`**

```typescript
import {
  createParamDecorator,
  ExecutionContext,
} from '@nestjs/common';
import { AccessTokenPayload } from './access-token-payload.interface';

interface AuthenticatedRequest {
  user: AccessTokenPayload;
}

export const CurrentUser = createParamDecorator(
  (_data: unknown, context: ExecutionContext): AccessTokenPayload => {
    const request = context
      .switchToHttp()
      .getRequest<AuthenticatedRequest>();

    return request.user;
  },
);
```

### 17.8 Create the authentication controller

**File: `src/auth/auth.controller.ts`**

```typescript
import {
  Body,
  Controller,
  Get,
  Post,
  UseGuards,
} from '@nestjs/common';
import { AccessTokenPayload } from './access-token-payload.interface';
import { AuthService } from './auth.service';
import { CurrentUser } from './current-user.decorator';
import { JwtAuthGuard } from './jwt-auth.guard';
import { LoginDto } from './dto/login.dto';
import { RegisterDto } from './dto/register.dto';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Post('register')
  register(@Body() dto: RegisterDto) {
    return this.authService.register(dto);
  }

  @Post('login')
  login(@Body() dto: LoginDto) {
    return this.authService.login(dto);
  }

  @Get('profile')
  @UseGuards(JwtAuthGuard)
  getProfile(@CurrentUser() user: AccessTokenPayload) {
    return user;
  }
}
```

### 17.9 Create the authentication module

**File: `src/auth/auth.module.ts`**

```typescript
import { Module } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { JwtModule } from '@nestjs/jwt';
import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { JwtAuthGuard } from './jwt-auth.guard';
import { UsersService } from './users.service';

@Module({
  imports: [
    JwtModule.registerAsync({
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => ({
        secret: configService.getOrThrow<string>('JWT_SECRET'),
        signOptions: { expiresIn: '15m' },
      }),
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, UsersService, JwtAuthGuard],
  exports: [JwtAuthGuard],
})
export class AuthModule {}
```

### 17.10 Register the module in the root module

Add `AuthModule` to the `imports` array of your existing `AppModule`:

```typescript
import { AuthModule } from './auth/auth.module';
```

```typescript
@Module({
  imports: [
    // Keep ConfigModule and any database module already configured here.
    AuthModule,
    TasksModule,
  ],
})
export class AppModule {}
```

The second code block shows the relevant module metadata, not a replacement for the complete `AppModule` you already built. Preserve the full `ConfigModule.forRoot()` configuration. If you enabled PostgreSQL in section 16, also preserve `TypeOrmModule.forRootAsync()` and keep `DATABASE_URL` required by your environment schema.

### 17.11 Test authentication

Start the server and register a user:

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"student@example.com","password":"A-Strong-Example-Password-123"}'
```

Copy the returned `accessToken` and request the protected profile endpoint:

```bash
curl http://localhost:3000/api/auth/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Log in with the same account:

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"student@example.com","password":"A-Strong-Example-Password-123"}'
```

### 17.12 Authentication security notes

This is a learning example, not a complete production identity system. Before production:

- Replace the in-memory user store with a persistent database repository.
- Enforce unique email addresses in the database.
- Keep access tokens short-lived and define a refresh-token strategy appropriate to the application.
- Store refresh tokens securely (commonly hashed in the database) and support revocation/rotation.
- Rate-limit login and registration endpoints.
- Use HTTPS in production.
- Never log passwords, access tokens, or refresh tokens.
- Return only public user fields; never return password hashes.
- Consider email verification, password reset, multi-factor authentication, and account lockout policies.
- Keep the JWT secret in a secrets manager or protected deployment environment variable.

---

## 18. API Documentation with Swagger

Swagger (OpenAPI) can generate interactive API documentation from NestJS controllers and decorators.

### 18.1 Install Swagger

```bash
npm install @nestjs/swagger
```

### 18.2 Configure Swagger in `main.ts`

Add the following imports and setup to the existing bootstrap function:

```typescript
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';
```

```typescript
const swaggerConfig = new DocumentBuilder()
  .setTitle('NestJS Learning API')
  .setDescription('A beginner-to-advanced NestJS practice API')
  .setVersion('1.0')
  .addBearerAuth()
  .build();

const swaggerDocument = SwaggerModule.createDocument(app, swaggerConfig);

// Do not expose the documentation routes publicly by accident in production.
if (configService.get<string>('NODE_ENV') !== 'production') {
  SwaggerModule.setup('docs', app, swaggerDocument);
}
```

With the global `api` prefix from the previous section, your API routes start with `/api`. The Swagger UI is available at:

```text
http://localhost:3000/docs
```

Nest's Swagger setup can also expose JSON and YAML specification routes. Protect or disable all documentation routes as appropriate for your deployment, not only the UI page.

### 18.3 Add Swagger decorators to a DTO

```typescript
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';
import { IsString, MaxLength, MinLength, ValidateIf } from 'class-validator';

export class CreateTaskDto {
  @ApiProperty({ example: 'Learn NestJS', minLength: 3, maxLength: 120 })
  @IsString()
  @MinLength(3)
  @MaxLength(120)
  title!: string;

  @ApiPropertyOptional({ example: 'Build a REST API' })
  @ValidateIf((_object, value) => value !== undefined)
  @IsString()
  @MaxLength(500)
  description?: string;
}
```

Swagger decorators describe the API contract. Keep runtime validation decorators as well; OpenAPI documentation does not validate incoming requests.

For protected endpoints, add `@ApiBearerAuth()` from `@nestjs/swagger` to the controller or handler so the OpenAPI document indicates that a bearer token is required.

---

## 19. CORS and Security

### 19.1 Configure CORS

CORS controls which browser origins may read responses from your API. It is not an authentication system and does not stop non-browser clients from sending requests.

Add this to the bootstrap function in `main.ts` after creating the app:

```typescript
const configService = app.get(ConfigService);

app.enableCors({
  origin: configService.getOrThrow<string>('CORS_ORIGIN'),
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: false,
});
```

When using cookie-based authentication, review the required `credentials` and cookie settings carefully. Do not combine credentialed requests with a wildcard origin.

### 19.2 Add HTTP security headers

For the default Express adapter, install Helmet:

```bash
npm install helmet
```

Then in `main.ts`:

```typescript
import helmet from 'helmet';

app.use(helmet());
```

Review your Content Security Policy and other headers against the needs of your application and any API documentation UI you expose.

### 19.3 Add rate limiting

Rate limiting helps reduce brute-force attempts and abusive request traffic. Install the official Nest throttler package:

```bash
npm install @nestjs/throttler
```

Add it to the root module providers and imports:

```typescript
import { APP_GUARD } from '@nestjs/core';
import { ThrottlerGuard, ThrottlerModule } from '@nestjs/throttler';

@Module({
  imports: [
    ThrottlerModule.forRoot([
      {
        ttl: 60_000,
        limit: 20,
      },
    ]),
    // Keep your other modules here.
  ],
  providers: [
    {
      provide: APP_GUARD,
      useClass: ThrottlerGuard,
    },
  ],
})
export class AppModule {}
```

This example permits up to 20 requests per 60-second window for a throttled client. Tune the policy to your application, and configure proxy handling correctly when running behind a trusted reverse proxy or load balancer.

When merging this into your own `AppModule`, add `ThrottlerModule.forRoot(...)` to its `imports` array and the `APP_GUARD` provider to its `providers` array. Keep your existing `ConfigModule`, `AuthModule`, `TasksModule`, and (if enabled) TypeORM configuration; do not replace them with a new module that omits your other imports.

### 19.4 Security checklist

- Validate all untrusted input.
- Authenticate users before exposing private resources.
- Check authorization on every protected operation.
- Hash passwords with a suitable password-hashing algorithm such as bcrypt or Argon2.
- Keep secrets outside source control.
- Use HTTPS in production.
- Apply rate limits to sensitive endpoints.
- Restrict CORS to the origins you actually use.
- Keep dependencies updated and monitor security advisories.
- Avoid returning internal errors, stack traces, or sensitive fields to clients.

---

## 20. API Versioning

API versioning allows clients to continue using an older API contract while a newer version is introduced.

NestJS supports URI, header, media-type, and custom versioning. URI versioning is easy to understand and is commonly used for public REST APIs.

Enable it in `main.ts`:

```typescript
import { VersioningType } from '@nestjs/common';

app.enableVersioning({
  type: VersioningType.URI,
});
```

Then add a version to a controller:

```typescript
import { Controller, Get } from '@nestjs/common';

@Controller({ path: 'products', version: '1' })
export class ProductsV1Controller {
  @Get()
  findAll() {
    return [{ id: 1, name: 'Keyboard' }];
  }
}
```

With a global prefix of `api`, the route becomes:

```text
GET /api/v1/products
```

When versioning is enabled, controllers without a version behave as version-neutral unless a global default version is configured. Add a version to every controller that should use a versioned URI.

---

## 21. Unit Testing

NestJS provides a testing package that creates a testing module and resolves providers in a way similar to a real Nest application.

### 21.1 Test the TasksService

**File: `src/tasks/tasks.service.spec.ts`**

```typescript
import { NotFoundException } from '@nestjs/common';
import { Test, TestingModule } from '@nestjs/testing';
import { CreateTaskDto } from './dto/create-task.dto';
import { TasksService } from './tasks.service';

describe('TasksService', () => {
  let service: TasksService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [TasksService],
    }).compile();

    service = module.get<TasksService>(TasksService);
  });

  it('creates a task', async () => {
    const dto: CreateTaskDto = {
      title: 'Study testing',
      description: 'Write a unit test',
    };

    const task = await service.create(dto);

    expect(task.id).toBeDefined();
    expect(task.title).toBe('Study testing');
    expect(task.completed).toBe(false);
  });

  it('finds a task after creating it', async () => {
    const task = await service.create({ title: 'Find this task' });

    await expect(service.findOne(task.id)).resolves.toEqual(task);
  });

  it('throws NotFoundException for an unknown task', async () => {
    await expect(
      service.findOne('00000000-0000-4000-8000-000000000000'),
    ).rejects.toThrow(NotFoundException);
  });
});
```

The test above targets the in-memory `TasksService` from section 7. If you replaced it with the TypeORM repository service from section 16, use a repository mock instead:

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { TaskEntity } from './task.entity';
import { TasksService } from './tasks.service';

describe('TasksService with TypeORM', () => {
  let service: TasksService;

  const mockRepository = {
    create: jest.fn(),
    save: jest.fn(),
    find: jest.fn(),
    findOneBy: jest.fn(),
    remove: jest.fn(),
  };

  beforeEach(async () => {
    jest.clearAllMocks();

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        TasksService,
        {
          provide: getRepositoryToken(TaskEntity),
          useValue: mockRepository,
        },
      ],
    }).compile();

    service = module.get<TasksService>(TasksService);
  });

  it('creates and saves a task entity', async () => {
    const dto = { title: 'Test database service' };
    const entity = { id: 'task-id', ...dto, completed: false } as TaskEntity;

    mockRepository.create.mockReturnValue(entity);
    mockRepository.save.mockResolvedValue(entity);

    await expect(service.create(dto)).resolves.toEqual(entity);
    expect(mockRepository.create).toHaveBeenCalledWith(dto);
    expect(mockRepository.save).toHaveBeenCalledWith(entity);
  });
});
```

### 21.2 Run tests

```bash
npm run test
```

Run tests in watch mode when supported by the generated project:

```bash
npm run test:watch
```

Run test coverage:

```bash
npm run test:cov
```

### 21.3 Types of tests

| Test type | What it checks |
|---|---|
| Unit test | One service, provider, pipe, guard, or other isolated unit. |
| Integration test | Multiple components working together, often with a test database. |
| End-to-end test | A real application request from HTTP entry point through the response. |

Mock external services when the purpose of the test is to verify your own business logic. Use a test database or disposable test environment for database integration tests.

---

## 22. Advanced NestJS Concepts

After you understand modules, controllers, providers, validation, persistence, and security, study these capabilities.

### 22.1 Custom providers

Custom providers let you inject a value or implementation using a token. They are useful when you want to switch between a real service and a mock implementation.

```typescript
import { Module } from '@nestjs/common';

export const PAYMENT_GATEWAY = Symbol('PAYMENT_GATEWAY');

export interface PaymentGateway {
  charge(amount: number): Promise<boolean>;
}

class DemoPaymentGateway implements PaymentGateway {
  async charge(amount: number): Promise<boolean> {
    return amount > 0;
  }
}

@Module({
  providers: [
    {
      provide: PAYMENT_GATEWAY,
      useClass: DemoPaymentGateway,
    },
  ],
  exports: [PAYMENT_GATEWAY],
})
export class PaymentsModule {}
```

Inject a token with `@Inject()`:

```typescript
import { Inject, Injectable } from '@nestjs/common';
import { PAYMENT_GATEWAY } from './payments.module';
import type { PaymentGateway } from './payments.module';

@Injectable()
export class CheckoutService {
  constructor(
    @Inject(PAYMENT_GATEWAY)
    private readonly paymentGateway: PaymentGateway,
  ) {}

  pay(amount: number): Promise<boolean> {
    return this.paymentGateway.charge(amount);
  }
}
```

In a larger application, put the token and interface in a separate file so that consumers do not need to import a module file.

### 22.2 Lifecycle hooks

Lifecycle hooks let providers run code during application startup or shutdown.

```typescript
import {
  Injectable,
  OnModuleDestroy,
  OnModuleInit,
} from '@nestjs/common';

@Injectable()
export class StartupService implements OnModuleInit, OnModuleDestroy {
  onModuleInit(): void {
    console.log('Application module initialized');
  }

  onModuleDestroy(): void {
    console.log('Application module is being destroyed');
  }
}
```

Use lifecycle hooks to initialize or close resources such as connections. Enable shutdown hooks when you need Nest to respond to operating-system termination signals:

```typescript
const app = await NestFactory.create(AppModule);
app.enableShutdownHooks();
```

### 22.3 Dynamic modules

Dynamic modules let a module be configured when it is imported. They are commonly used by reusable libraries that need options, such as a database or mail module.

Learn the `forRoot()`, `forRootAsync()`, and `register()` patterns in the official dynamic modules documentation. Prefer an established Nest integration when one already supports the requirement.

### 22.4 Background jobs and queues

Queues move slow or retryable work outside the HTTP request cycle. Typical jobs include sending email, generating reports, resizing images, and processing payments.

A queue system normally requires:

1. A queue backend such as Redis.
2. A producer that adds jobs to the queue.
3. A worker or processor that handles jobs.
4. Retry, timeout, and failure policies.
5. Monitoring for waiting, active, completed, and failed jobs.

NestJS supports queue integrations including Bull and BullMQ. Read the current official queue guide before installing packages because the APIs and package names differ between the two integrations.

### 22.5 WebSockets

WebSockets provide two-way communication between a client and server over a persistent connection. Use them for chat, live notifications, collaborative features, and real-time dashboards.

NestJS provides gateways and supports WebSocket adapters. Study gateway lifecycle, authentication, validation, and scaling before deploying a multi-instance real-time service.

### 22.6 Microservices

Microservices communicate through message-based or request-response transports. NestJS provides transport integrations for systems such as Redis, MQTT, NATS, RabbitMQ, Kafka, and gRPC.

Choose microservices when independent deployment, scaling, or ownership boundaries justify the extra operational complexity. Do not split a simple application into microservices just because the framework supports them.

### 22.7 GraphQL

GraphQL lets clients request the fields they need through a schema. NestJS supports code-first and schema-first approaches, resolvers, mutations, subscriptions, and federation.

Use GraphQL when its flexible query model provides a clear benefit to the clients of your API. A REST API is often simpler for conventional resource-based services.

### 22.8 Caching

Caching stores frequently used data so it does not need to be recomputed or reloaded on every request. Consider cache expiration, invalidation, and consistency before enabling it.

NestJS provides cache-manager integration. A cache is an optimization and should not become the only persistent source of important data.

### 22.9 Scheduling

Scheduled tasks run at configured times or intervals. Common uses include cleanup, periodic reports, and synchronization jobs.

Use a scheduler for time-based work and a queue for work that needs retries, distributed processing, or worker-level control. In a multi-instance deployment, make sure a scheduled task is not unintentionally executed by every instance.

### 22.10 Observability and health checks

Production services should expose enough information to understand their health and behavior:

- Structured application logs.
- Request metrics, latency, and error rates.
- Distributed traces across service boundaries.
- Health checks for the application and its dependencies.
- Alerts for failures and abnormal traffic.

Avoid placing passwords, access tokens, personal data, or other secrets in logs and traces.

---

## 23. Build and Production

### 23.1 Final consolidated application files

The following `AppModule` is a complete root module for the in-memory Tasks API after adding configuration, authentication, and global rate limiting. It includes the dependencies used in the earlier sections. Install the corresponding packages before using this version.

#### 23.1.1 Final AppModule

**File: `src/app.module.ts` — in-memory storage**

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { APP_GUARD } from '@nestjs/core';
import { ThrottlerGuard, ThrottlerModule } from '@nestjs/throttler';
import { z } from 'zod';
import { AuthModule } from './auth/auth.module';
import { TasksModule } from './tasks/tasks.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      validationSchema: z.object({
        NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
        PORT: z.coerce.number().int().min(1).max(65535).default(3000),
        JWT_SECRET: z.string().min(32),
        CORS_ORIGIN: z.string().url().default('http://localhost:5173'),
        DATABASE_URL: z.string().url().optional(),
      }),
    }),
    ThrottlerModule.forRoot([
      {
        ttl: 60_000,
        limit: 20,
      },
    ]),
    AuthModule,
    TasksModule,
  ],
  providers: [
    {
      provide: APP_GUARD,
      useClass: ThrottlerGuard,
    },
  ],
})
export class AppModule {}
```

If you use PostgreSQL and TypeORM, keep the same modules and throttler provider but make `DATABASE_URL` required in the Zod schema and add this import to `imports`:

```typescript
TypeOrmModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (configService: ConfigService) => ({
    type: 'postgres' as const,
    url: configService.getOrThrow<string>('DATABASE_URL'),
    autoLoadEntities: true,
    synchronize: false,
  }),
}),
```

Also add `ConfigService` and `TypeOrmModule` to the imports at the top of `app.module.ts`. Keep `TypeOrmModule.forFeature([TaskEntity])` in `TasksModule` and use the TypeORM version of `TasksService`. The in-memory `UsersService` from the JWT example must also be replaced with a database-backed user repository before production.

#### 23.1.2 Final consolidated `main.ts`

After installing the optional Swagger and Helmet packages, this is a complete bootstrap file that combines the configuration, validation, CORS, security headers, exception filter, and development-only Swagger setup shown earlier. It assumes the project uses the Express adapter.

**File: `src/main.ts`**

```typescript
import helmet from 'helmet';
import { ValidationPipe } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { NestFactory } from '@nestjs/core';
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';
import { AppModule } from './app.module';
import { HttpExceptionFilter } from './common/filters/http-exception.filter';

async function bootstrap(): Promise<void> {
  const app = await NestFactory.create(AppModule);
  const configService = app.get(ConfigService);

  app.setGlobalPrefix('api');
  app.use(helmet());
  app.enableCors({
    origin: configService.getOrThrow<string>('CORS_ORIGIN'),
    methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
    allowedHeaders: ['Content-Type', 'Authorization'],
    credentials: false,
  });

  app.useGlobalPipes(
    new ValidationPipe({
      transform: true,
      whitelist: true,
      forbidNonWhitelisted: true,
    }),
  );
  app.useGlobalFilters(new HttpExceptionFilter());
  app.enableShutdownHooks();

  const swaggerConfig = new DocumentBuilder()
    .setTitle('NestJS Learning API')
    .setDescription('A beginner-to-advanced NestJS practice API')
    .setVersion('1.0')
    .addBearerAuth()
    .build();

  if (configService.get<string>('NODE_ENV') !== 'production') {
    const swaggerDocument = SwaggerModule.createDocument(app, swaggerConfig);
    SwaggerModule.setup('docs', app, swaggerDocument);
  }

  const port = configService.get<number>('PORT', 3000);
  await app.listen(port);
}

void bootstrap();
```

If you do not install Swagger or Helmet, remove their imports and the corresponding setup calls. If you use Fastify, use Fastify-compatible security and request/response integrations.

### 23.2 Build the application

```bash
npm run build
```

The compiled application is normally written to the `dist/` directory.

### 23.3 Run the compiled application

```bash
node dist/main.js
```

Set production environment variables in the deployment environment. Do not copy a developer's `.env` file into a public repository or container image.

### 23.4 Example Dockerfile

This example assumes the project uses the CommonJS setup created earlier and has a `package-lock.json` file.

**File: `Dockerfile`**

```dockerfile
FROM node:24-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:24-alpine AS production

WORKDIR /app
ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev

COPY --from=build /app/dist ./dist

EXPOSE 3000
CMD ["node", "dist/main.js"]
```

Use a currently supported Node.js image tag that matches your tested runtime. Configure secrets and environment values through your container platform, not by hard-coding them in the Dockerfile.

### 23.5 Production checklist

- [ ] `NODE_ENV=production` is configured.
- [ ] Secrets are stored in a secret manager or protected deployment variables.
- [ ] Database migrations run through a controlled deployment step.
- [ ] Database connections and external clients close cleanly on shutdown.
- [ ] DTO validation is enabled.
- [ ] Authentication and authorization are tested.
- [ ] Rate limits are configured for sensitive endpoints.
- [ ] CORS allows only intended browser origins.
- [ ] HTTPS is enabled at the public entry point.
- [ ] Swagger and debugging routes are disabled or protected as required.
- [ ] Logs do not contain secrets or sensitive personal information.
- [ ] Unit, integration, and end-to-end tests run in CI.
- [ ] Dependencies are reviewed and updated regularly.
- [ ] Health checks and monitoring are configured.

---

## 24. Common Commands

| Command | Purpose |
|---|---|
| `nest new project-name` | Create a NestJS application. |
| `nest g module users` | Generate a module. |
| `nest g controller users` | Generate a controller. |
| `nest g service users` | Generate a service. |
| `npm run start` | Start the application. |
| `npm run start:dev` | Start in development/watch mode. |
| `npm run start:prod` | Run the generated production start script, if present. |
| `npm run build` | Compile the application. |
| `npm run test` | Run unit tests. |
| `npm run test:watch` | Run tests in watch mode, if configured. |
| `npm run test:cov` | Run tests with coverage, if configured. |
| `npm run test:e2e` | Run end-to-end tests, if configured. |
| `nest info` | Display Nest package and environment information. |
| `nest --help` | Display CLI help. |

Scripts can differ by the project template and CLI version. Check the `scripts` section of your own `package.json` before relying on a command.

---

## 25. Best Practices

### Project structure

- Group files by feature, such as `users`, `products`, `orders`, and `auth`.
- Keep controllers focused on HTTP input and output.
- Keep business logic in services or domain providers.
- Use modules to define clear feature boundaries.
- Export only providers that other modules actually need.

### TypeScript and validation

- Keep TypeScript strict mode enabled.
- Use DTO classes for request validation.
- Do not assume a TypeScript interface validates incoming JSON.
- Validate query parameters, route parameters, headers, and request bodies where appropriate.
- Avoid `any` when a more accurate type is possible.

### Database and business logic

- Keep database access behind a service or repository boundary.
- Use migrations for schema changes.
- Use transactions for operations that must be atomic.
- Add pagination and filtering to large list endpoints.
- Do not expose persistence entities directly when they contain private fields.

### Security

- Never commit secrets or real environment files.
- Hash passwords; never store plaintext passwords.
- Verify authorization for every sensitive operation.
- Use secure token expiration and revocation policies.
- Apply rate limits to login, password reset, and other abuse-prone endpoints.
- Keep dependencies patched.

### Maintainability

- Write unit tests for business logic.
- Write end-to-end tests for important user flows.
- Use consistent error responses.
- Document API contracts.
- Log useful context without logging sensitive values.
- Prefer simple architecture until complexity requires more structure.

---

## 26. Learning Roadmap

Follow this order to build knowledge step by step:

| Level | Topics | Practice project |
|---|---|---|
| Beginner | Node.js, TypeScript, CLI, modules, controllers, providers | Hello API |
| Beginner+ | DTOs, pipes, validation, status codes, exceptions | Tasks CRUD API |
| Intermediate | Middleware, guards, interceptors, custom decorators | Protected task API |
| Intermediate+ | Configuration, PostgreSQL, ORM, migrations | Database-backed API |
| Advanced | JWT, roles, testing, Swagger, rate limiting | Secure API |
| Advanced+ | Queues, caching, WebSockets, GraphQL, microservices | Real-time or distributed app |
| Production | Docker, CI/CD, observability, health checks, deployment | Production-ready service |

### Recommended practice projects

1. **Task Manager API** — users, tasks, status, validation, and CRUD.
2. **Blog API** — posts, comments, tags, authentication, and pagination.
3. **E-commerce API** — products, categories, orders, inventory, and roles.
4. **Chat Backend** — accounts, rooms, WebSockets, and message persistence.
5. **Booking API** — availability, reservations, transactions, and notifications.

---

## 27. Official Resources

Use official documentation for version-sensitive details and deeper examples:

- [NestJS Documentation](https://docs.nestjs.com/)
- [NestJS First Steps](https://docs.nestjs.com/first-steps)
- [NestJS CLI](https://docs.nestjs.com/cli/overview)
- [Controllers](https://docs.nestjs.com/controllers)
- [Providers](https://docs.nestjs.com/providers)
- [Modules](https://docs.nestjs.com/modules)
- [Middleware](https://docs.nestjs.com/middleware)
- [Pipes and Validation](https://docs.nestjs.com/techniques/validation)
- [Exception Filters](https://docs.nestjs.com/exception-filters)
- [Guards](https://docs.nestjs.com/guards)
- [Interceptors](https://docs.nestjs.com/interceptors)
- [Configuration](https://docs.nestjs.com/techniques/configuration)
- [Database Integration](https://docs.nestjs.com/techniques/database)
- [Authentication](https://docs.nestjs.com/security/authentication)
- [Authorization](https://docs.nestjs.com/security/authorization)
- [Rate Limiting](https://docs.nestjs.com/security/rate-limiting)
- [API Versioning](https://docs.nestjs.com/techniques/versioning)
- [Testing](https://docs.nestjs.com/fundamentals/testing)
- [OpenAPI / Swagger](https://docs.nestjs.com/openapi/introduction)
- [Queues](https://docs.nestjs.com/techniques/queues)
- [WebSockets](https://docs.nestjs.com/websockets/gateways)
- [Microservices](https://docs.nestjs.com/microservices/basics)
- [GraphQL](https://docs.nestjs.com/graphql/quick-start)
- [Node.js Downloads](https://nodejs.org/en/download)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)

---

<p align="center">
  <strong>Keep practicing. Build small projects, test your code, and improve them step by step.</strong>
</p>

<p align="center">
  Made for learning NestJS from beginner to advanced.
</p>

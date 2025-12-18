# 🚀 Complete Feature Development Guide

A step-by-step guide to add new features to your NestJS GraphQL TypeORM PostgreSQL application.

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Method 1: Using Code Generator (Recommended)](#method-1-using-code-generator-recommended)
3. [Method 2: Manual Feature Creation](#method-2-manual-feature-creation)
4. [Complete Feature Example: Product Module](#complete-feature-example-product-module)
5. [Advanced Topics](#advanced-topics)
6. [Testing Your Feature](#testing-your-feature)
7. [Database Migration](#database-migration)
8. [Common Patterns & Best Practices](#common-patterns--best-practices)

---

## Architecture Overview

Your application follows a **modular architecture** with these layers:

```
Feature Module
├── entity.ts          (TypeORM Database Model)
├── input.ts           (GraphQL Input Types)
├── *.repository.ts    (Database Access Layer)
├── *.service.ts       (Business Logic Layer)
├── *.resolver.ts      (GraphQL API Layer)
├── *.module.ts        (NestJS Module Config)
└── *.spec.ts          (Tests)
```

**Flow**: GraphQL Resolver → Service → Repository → Database Entity

---

## Method 1: Using Code Generator (Recommended)

The quickest way to scaffold a new feature is using the built-in Plop generator.

### Step 1: Run the Generator

```bash
yarn g
```

### Step 2: Answer Generator Prompts

The generator will ask you:

| Question | Example | Notes |
|----------|---------|-------|
| **Table Name** | `product` | Creates a folder with this name (lowercase) |
| **Do you want to create a jest?** | `yes` | Creates test files if yes |
| **Select columns to include** | `createdAt, updatedAt` | Standard timestamps |
| **ID format** | `uuid` or `increment` | Recommended: `uuid` for production |
| **First data column name** | `name` | Main column for your entity |
| **Column type** | `string`, `number`, `boolean` | Data type |
| **Is column required?** | `yes` | Make it nullable or required |

### Step 3: Verify Generated Files

The generator creates:
```
src/product/
├── entities/product.entity.ts
├── inputs/product.input.ts
├── product.module.ts
├── product.resolver.ts
├── product.service.ts
├── product.repository.ts
├── product.module.integration.spec.ts
├── product.resolver.spec.ts
└── product.service.spec.ts
```

### Step 4: Import Module in app.module.ts

The generator automatically adds the import to `app.module.ts`:

```typescript
import { ProductModule } from './product/product.module';

@Module({
  imports: [
    // ... other imports
    ProductModule,
  ],
})
export class AppModule {}
```

### Step 5: Customize Generated Files

Edit the generated files to add your specific business logic (see [Complete Feature Example](#complete-feature-example-product-module) below).

---

## Method 2: Manual Feature Creation

For more control or to add features beyond what the generator supports, create files manually.

### Step 1: Create Feature Folder

```bash
mkdir -p src/product/entities
mkdir -p src/product/inputs
```

### Step 2: Create Entity File

**File**: `src/product/entities/product.entity.ts`

```typescript
import { Field, ID, ObjectType } from '@nestjs/graphql';
import {
  Column,
  CreateDateColumn,
  Entity,
  PrimaryGeneratedColumn,
  UpdateDateColumn,
} from 'typeorm';

@ObjectType()
@Entity()
export class Product {
  @Field(() => ID)
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Field(() => String)
  @Column()
  name: string;

  @Field(() => String)
  @Column()
  description: string;

  @Field(() => Number)
  @Column('decimal', { precision: 10, scale: 2 })
  price: number;

  @Field(() => Number)
  @Column({ default: 0 })
  stock: number;

  @Field(() => Date)
  @CreateDateColumn({ type: 'timestamp with time zone' })
  createdAt: Date;

  @Field(() => Date)
  @UpdateDateColumn({ type: 'timestamp with time zone' })
  updatedAt: Date;
}
```

**Key Points:**
- `@ObjectType()` - Makes this available in GraphQL
- `@Entity()` - TypeORM database table
- `@Field()` - Exposes field to GraphQL
- `@Column()` - Database column config
- `@PrimaryGeneratedColumn('uuid')` - Auto-generates UUID

### Step 3: Create Input File

**File**: `src/product/inputs/product.input.ts`

```typescript
import { Field, InputType } from '@nestjs/graphql';
import { IsNotEmpty, IsOptional, IsPositive } from 'class-validator';
import { Product } from '../entities/product.entity';

@InputType()
export class CreateProductInput implements Partial<Product> {
  @Field(() => String)
  @IsNotEmpty()
  name: string;

  @Field(() => String)
  @IsNotEmpty()
  description: string;

  @Field(() => Number)
  @IsNotEmpty()
  @IsPositive()
  price: number;

  @Field(() => Number)
  @IsNotEmpty()
  @IsPositive()
  stock: number;
}

@InputType()
export class UpdateProductInput implements Partial<Product> {
  @Field(() => String, { nullable: true })
  @IsOptional()
  name?: string;

  @Field(() => String, { nullable: true })
  @IsOptional()
  description?: string;

  @Field(() => Number, { nullable: true })
  @IsOptional()
  @IsPositive()
  price?: number;

  @Field(() => Number, { nullable: true })
  @IsOptional()
  price?: number;

  @Field(() => Number, { nullable: true })
  @IsOptional()
  stock?: number;
}

@InputType()
export class GetManyProductInput implements Partial<Product> {
  @Field(() => String, { nullable: true })
  @IsOptional()
  name?: string;

  @Field(() => Number, { nullable: true })
  @IsOptional()
  @IsPositive()
  minPrice?: number;

  @Field(() => Number, { nullable: true })
  @IsOptional()
  @IsPositive()
  maxPrice?: number;
}
```

**Key Points:**
- `@InputType()` - GraphQL input types (not returned, only sent as arguments)
- `@IsNotEmpty()` - Validation decorator
- `implements Partial<Entity>` - Type safety

### Step 4: Create Repository

**File**: `src/product/product.repository.ts`

```typescript
import { CustomRepository } from '../common/decorators/typeorm.decorator';
import { ExtendedRepository } from '../common/graphql/customExtended';
import { Product } from './entities/product.entity';

@CustomRepository(Product)
export class ProductRepository extends ExtendedRepository<Product> {
  // Add custom database queries here if needed
  
  async findByNameAndPriceRange(
    name: string,
    minPrice: number,
    maxPrice: number,
  ) {
    return this.find({
      where: {
        name: ILike(`%${name}%`), // Case-insensitive search
        price: Between(minPrice, maxPrice),
      },
    });
  }
}
```

**Key Points:**
- Extends `ExtendedRepository` for built-in CRUD methods
- Add custom queries as needed
- `@CustomRepository()` decorator registers with NestJS

### Step 5: Create Service

**File**: `src/product/product.service.ts`

```typescript
import { Injectable } from '@nestjs/common';
import { FindOptionsWhere } from 'typeorm';
import { CustomCache } from 'src/cache/custom-cache.decorator';
import { OneRepoQuery, RepoQuery } from 'src/common/graphql/types';
import { Product } from './entities/product.entity';
import {
  CreateProductInput,
  UpdateProductInput,
} from './inputs/product.input';
import { ProductRepository } from './product.repository';

@Injectable()
export class ProductService {
  constructor(private readonly productRepository: ProductRepository) {}

  @CustomCache({ logger: console.log, ttl: 5000 })
  getMany(option?: RepoQuery<Product>) {
    return this.productRepository.getMany(option);
  }

  getOne(option: OneRepoQuery<Product>) {
    return this.productRepository.getOne(option);
  }

  doesExist(where: FindOptionsWhere<Product>) {
    return this.productRepository.exists({ where });
  }

  create(input: CreateProductInput): Promise<Product> {
    const product = this.productRepository.create(input);
    return this.productRepository.save(product);
  }

  update(id: string, input: UpdateProductInput) {
    const product = this.productRepository.create(input);
    return this.productRepository.update(id, product);
  }

  delete(id: string) {
    return this.productRepository.delete({ id });
  }

  // Custom business logic methods
  async decreaseStock(id: string, quantity: number) {
    const product = await this.getOne({ where: { id } });
    if (product.stock < quantity) {
      throw new Error('Insufficient stock');
    }
    return this.update(id, { stock: product.stock - quantity });
  }
}
```

**Key Points:**
- `@CustomCache()` - Caches method results with TTL (time-to-live)
- Inject repository and use its methods
- Add custom business logic methods

### Step 6: Create Resolver

**File**: `src/product/product.resolver.ts`

```typescript
import { Args, Mutation, Query, Resolver } from '@nestjs/graphql';
import GraphQLJSON from 'graphql-type-json';
import { UseAuthGuard } from 'src/common/decorators/auth-guard.decorator';
import { GraphQLQueryToOption } from 'src/common/decorators/option.decorator';
import { UseRepositoryInterceptor } from 'src/common/decorators/repository-interceptor.decorator';
import { GetManyInput, GetOneInput } from 'src/common/graphql/custom.input';
import { GetInfoFromQueryProps } from 'src/common/graphql/utils/types';
import { CustomCache } from 'src/cache/custom-cache.decorator';
import { CurrentUser } from 'src/common/decorators/user.decorator';
import { AccessTokenPayload } from 'src/auth/models/access-token.payload';

import { Product } from './entities/product.entity';
import {
  CreateProductInput,
  UpdateProductInput,
  GetManyProductInput,
} from './inputs/product.input';
import { ProductService } from './product.service';

@Resolver()
export class ProductResolver {
  constructor(private readonly productService: ProductService) {}

  @Query(() => GetUserType) // Use appropriate return type
  @UseRepositoryInterceptor(Product)
  @CustomCache({ logger: console.log, ttl: 5000 })
  getManyProducts(
    @Args({ name: 'input', nullable: true })
    condition: GetManyInput<Product>,
    @GraphQLQueryToOption<Product>()
    option: GetInfoFromQueryProps<Product>,
  ) {
    return this.productService.getMany({ ...condition, ...option });
  }

  @Query(() => Product)
  @UseRepositoryInterceptor(Product)
  getOneProduct(
    @Args({ name: 'input' })
    condition: GetOneInput<Product>,
    @GraphQLQueryToOption<Product>()
    option: GetInfoFromQueryProps<Product>,
  ) {
    return this.productService.getOne({ ...condition, ...option });
  }

  @Mutation(() => Product)
  @UseAuthGuard() // Requires authentication
  createProduct(@Args('input') input: CreateProductInput) {
    return this.productService.create(input);
  }

  @Mutation(() => GraphQLJSON)
  @UseAuthGuard()
  updateProduct(
    @Args('id') id: string,
    @Args('input') input: UpdateProductInput,
  ) {
    return this.productService.update(id, input);
  }

  @Mutation(() => GraphQLJSON)
  @UseAuthGuard()
  deleteProduct(@Args('id') id: string) {
    return this.productService.delete(id);
  }

  @Mutation(() => Product)
  @UseAuthGuard()
  decreaseProductStock(
    @Args('id') id: string,
    @Args('quantity') quantity: number,
  ) {
    return this.productService.decreaseStock(id, quantity);
  }
}
```

**Key Points:**
- `@Query()` - GraphQL read operation
- `@Mutation()` - GraphQL write operation
- `@UseAuthGuard()` - Restricts access to authenticated users
- `@UseRepositoryInterceptor()` - Enables dynamic field selection

### Step 7: Create Module

**File**: `src/product/product.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmExModule } from '../common/modules/typeorm.module';
import { ProductRepository } from './product.repository';
import { ProductResolver } from './product.resolver';
import { ProductService } from './product.service';

@Module({
  imports: [TypeOrmExModule.forCustomRepository([ProductRepository])],
  providers: [ProductResolver, ProductService],
  exports: [ProductService],
})
export class ProductModule {}
```

**Key Points:**
- Import custom repository via `TypeOrmExModule`
- Provide resolver and service
- Export service for use in other modules

### Step 8: Register in app.module.ts

**File**: `src/app.module.ts`

```typescript
import { ProductModule } from './product/product.module';

@Module({
  imports: [
    // ... existing imports
    ProductModule,
  ],
})
export class AppModule {}
```

---

## Complete Feature Example: Product Module

Here's a **realistic complete example** with advanced features:

### Entity with Relations

```typescript
// src/product/entities/product.entity.ts
import { Field, ID, ObjectType } from '@nestjs/graphql';
import {
  Column,
  CreateDateColumn,
  Entity,
  ManyToOne,
  OneToMany,
  PrimaryGeneratedColumn,
  UpdateDateColumn,
  JoinColumn,
} from 'typeorm';
import { Category } from '../category/entities/category.entity';
import { Review } from '../review/entities/review.entity';

@ObjectType()
@Entity()
export class Product {
  @Field(() => ID)
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Field(() => String)
  @Column()
  name: string;

  @Field(() => String)
  @Column('text')
  description: string;

  @Field(() => Number)
  @Column('decimal', { precision: 10, scale: 2 })
  price: number;

  @Field(() => Number)
  @Column({ default: 0 })
  stock: number;

  @Field(() => Boolean)
  @Column({ default: true })
  isActive: boolean;

  // Relations
  @Field(() => Category)
  @ManyToOne(() => Category, (category) => category.products)
  @JoinColumn()
  category: Category;

  @Field(() => [Review])
  @OneToMany(() => Review, (review) => review.product, {
    cascade: true,
  })
  reviews: Review[];

  @Field(() => Number)
  @Column('decimal', { precision: 3, scale: 2, default: 0 })
  averageRating: number;

  @Field(() => Date)
  @CreateDateColumn({ type: 'timestamp with time zone' })
  createdAt: Date;

  @Field(() => Date)
  @UpdateDateColumn({ type: 'timestamp with time zone' })
  updatedAt: Date;
}
```

### Service with Custom Logic

```typescript
// src/product/product.service.ts
import { Injectable, BadRequestException } from '@nestjs/common';
import { FindOptionsWhere } from 'typeorm';
import { CustomCache } from 'src/cache/custom-cache.decorator';
import { OneRepoQuery, RepoQuery } from 'src/common/graphql/types';
import { Product } from './entities/product.entity';
import {
  CreateProductInput,
  UpdateProductInput,
} from './inputs/product.input';
import { ProductRepository } from './product.repository';

@Injectable()
export class ProductService {
  constructor(private readonly productRepository: ProductRepository) {}

  @CustomCache({ logger: console.log, ttl: 5000 })
  getMany(option?: RepoQuery<Product>) {
    return this.productRepository.getMany(option);
  }

  getOne(option: OneRepoQuery<Product>) {
    return this.productRepository.getOne(option);
  }

  create(input: CreateProductInput): Promise<Product> {
    const product = this.productRepository.create(input);
    return this.productRepository.save(product);
  }

  update(id: string, input: UpdateProductInput) {
    const product = this.productRepository.create(input);
    return this.productRepository.update(id, product);
  }

  delete(id: string) {
    return this.productRepository.delete({ id });
  }

  async decreaseStock(id: string, quantity: number) {
    const product = await this.productRepository.findOne({
      where: { id },
    });

    if (!product) {
      throw new BadRequestException('Product not found');
    }

    if (product.stock < quantity) {
      throw new BadRequestException('Insufficient stock');
    }

    const updatedStock = product.stock - quantity;
    return this.productRepository.update(id, {
      stock: updatedStock,
    });
  }

  async increaseStock(id: string, quantity: number) {
    return this.productRepository.update(id, {
      stock: () => `stock + ${quantity}`,
    });
  }

  async getProductsByCategory(categoryId: string) {
    return this.productRepository.find({
      where: { category: { id: categoryId }, isActive: true },
      relations: ['category', 'reviews'],
    });
  }

  async searchProducts(searchTerm: string) {
    return this.productRepository.find({
      where: [
        { name: ILike(`%${searchTerm}%`), isActive: true },
        { description: ILike(`%${searchTerm}%`), isActive: true },
      ],
    });
  }
}
```

### Resolver with Advanced Queries

```typescript
// src/product/product.resolver.ts
import { Args, Mutation, Query, Resolver, Field, ObjectType } from '@nestjs/graphql';
import GraphQLJSON from 'graphql-type-json';
import { UseAuthGuard } from 'src/common/decorators/auth-guard.decorator';
import { GraphQLQueryToOption } from 'src/common/decorators/option.decorator';
import { UseRepositoryInterceptor } from 'src/common/decorators/repository-interceptor.decorator';
import { GetManyInput, GetOneInput } from 'src/common/graphql/custom.input';
import { GetInfoFromQueryProps } from 'src/common/graphql/utils/types';
import { CustomCache } from 'src/cache/custom-cache.decorator';
import { Product } from './entities/product.entity';
import {
  CreateProductInput,
  UpdateProductInput,
} from './inputs/product.input';
import { ProductService } from './product.service';

@ObjectType()
export class ProductListResult {
  @Field(() => [Product])
  data: Product[];

  @Field(() => Number)
  total: number;
}

@Resolver()
export class ProductResolver {
  constructor(private readonly productService: ProductService) {}

  @Query(() => ProductListResult)
  @UseRepositoryInterceptor(Product)
  @CustomCache({ logger: console.log, ttl: 5000 })
  getManyProducts(
    @Args({ name: 'input', nullable: true })
    condition: GetManyInput<Product>,
    @GraphQLQueryToOption<Product>()
    option: GetInfoFromQueryProps<Product>,
  ) {
    return this.productService.getMany({ ...condition, ...option });
  }

  @Query(() => Product)
  @UseRepositoryInterceptor(Product)
  getOneProduct(
    @Args({ name: 'input' })
    condition: GetOneInput<Product>,
    @GraphQLQueryToOption<Product>()
    option: GetInfoFromQueryProps<Product>,
  ) {
    return this.productService.getOne({ ...condition, ...option });
  }

  @Query(() => [Product])
  @UseRepositoryInterceptor(Product)
  @CustomCache({ logger: console.log, ttl: 5000 })
  searchProducts(@Args('searchTerm') searchTerm: string) {
    return this.productService.searchProducts(searchTerm);
  }

  @Query(() => [Product])
  @UseRepositoryInterceptor(Product)
  @CustomCache({ logger: console.log, ttl: 5000 })
  getProductsByCategory(@Args('categoryId') categoryId: string) {
    return this.productService.getProductsByCategory(categoryId);
  }

  @Mutation(() => Product)
  @UseAuthGuard()
  createProduct(@Args('input') input: CreateProductInput) {
    return this.productService.create(input);
  }

  @Mutation(() => GraphQLJSON)
  @UseAuthGuard()
  updateProduct(
    @Args('id') id: string,
    @Args('input') input: UpdateProductInput,
  ) {
    return this.productService.update(id, input);
  }

  @Mutation(() => GraphQLJSON)
  @UseAuthGuard()
  deleteProduct(@Args('id') id: string) {
    return this.productService.delete(id);
  }

  @Mutation(() => Product)
  @UseAuthGuard()
  decreaseProductStock(
    @Args('id') id: string,
    @Args('quantity') quantity: number,
  ) {
    return this.productService.decreaseStock(id, quantity);
  }

  @Mutation(() => Product)
  @UseAuthGuard()
  increaseProductStock(
    @Args('id') id: string,
    @Args('quantity') quantity: number,
  ) {
    return this.productService.increaseStock(id, quantity);
  }
}
```

---

## Advanced Topics

### 1. Adding Relations Between Entities

```typescript
// Product has many Reviews
@Field(() => [Review])
@OneToMany(() => Review, (review) => review.product, {
  cascade: true,  // Delete reviews when product is deleted
  lazy: true,     // Load only when accessed
})
reviews: Review[];

// Review belongs to Product
@Field(() => Product)
@ManyToOne(() => Product, (product) => product.reviews)
@JoinColumn()
product: Product;
```

### 2. Custom Repository Methods

```typescript
@CustomRepository(Product)
export class ProductRepository extends ExtendedRepository<Product> {
  async findActiveProductsByMinPrice(minPrice: number) {
    return this.createQueryBuilder('product')
      .where('product.price >= :minPrice', { minPrice })
      .andWhere('product.isActive = :isActive', { isActive: true })
      .leftJoinAndSelect('product.category', 'category')
      .orderBy('product.price', 'ASC')
      .getMany();
  }

  async countByCategory(categoryId: string) {
    return this.count({ where: { category: { id: categoryId } } });
  }
}
```

### 3. Enum Types

```typescript
export const ProductStatus = {
  DRAFT: 'DRAFT',
  PUBLISHED: 'PUBLISHED',
  ARCHIVED: 'ARCHIVED',
} as const;

export type ProductStatusType = 
  (typeof ProductStatus)[keyof typeof ProductStatus];

registerEnumType(ProductStatus, { name: 'ProductStatus' });

@Field(() => ProductStatus)
@Column({
  type: 'enum',
  enum: ProductStatus,
  default: ProductStatus.DRAFT,
})
status: ProductStatusType;
```

### 4. Validation Rules

```typescript
import {
  IsNotEmpty,
  IsOptional,
  IsPositive,
  IsEmail,
  MinLength,
  MaxLength,
  IsEnum,
  IsBoolean,
  IsDate,
  ValidateNested,
  ArrayNotEmpty,
} from 'class-validator';
import { Type } from 'class-transformer';

@InputType()
export class CreateProductInput {
  @Field(() => String)
  @IsNotEmpty()
  @MinLength(3)
  @MaxLength(255)
  name: string;

  @Field(() => Number)
  @IsNotEmpty()
  @IsPositive()
  price: number;

  @Field(() => ProductStatus)
  @IsEnum(ProductStatus)
  status: ProductStatusType;

  @Field(() => Boolean)
  @IsBoolean()
  isActive: boolean;

  @Field(() => [String])
  @ArrayNotEmpty()
  tags: string[];
}
```

### 5. Field-Level Permissions

```typescript
import { UseFieldPermissions } from 'src/common/decorators/field-permission.decorator';
import { UserRole } from '../user/entities/user.entity';

@ObjectType()
export class Product {
  @Field(() => String)
  name: string;

  @Field(() => Number)
  @UseFieldPermissions(UserRole.ADMIN) // Only admins see cost
  cost: number;

  @Field(() => String)
  @UseFieldPermissions(UserRole.ADMIN) // Only admins see supplier
  supplierInfo: string;
}
```

### 6. Caching Strategies

```typescript
@Injectable()
export class ProductService {
  // Cache for 5 seconds
  @CustomCache({ ttl: 5000 })
  getPopularProducts() {
    return this.productRepository.find({
      where: { isActive: true },
      order: { avgRating: 'DESC' },
      take: 10,
    });
  }

  // No cache - always fresh
  getProductStock(id: string) {
    return this.productRepository.findOne({
      where: { id },
      select: ['id', 'stock'],
    });
  }

  // Custom cache key
  @CustomCache({ 
    ttl: 10000,
    key: (args) => `product:${args[0]}`
  })
  getProductDetails(id: string) {
    return this.productRepository.findOne({ where: { id } });
  }
}
```

---

## Testing Your Feature

### Unit Tests (Service)

**File**: `src/product/product.service.spec.ts`

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { ProductService } from './product.service';
import { ProductRepository } from './product.repository';

describe('ProductService', () => {
  let service: ProductService;
  let repository: ProductRepository;

  beforeEach(async () => {
    const mockRepository = {
      getMany: jest.fn(),
      getOne: jest.fn(),
      create: jest.fn(),
      save: jest.fn(),
      update: jest.fn(),
      delete: jest.fn(),
    };

    const module: TestingModule = await Test.createTestingModule({
      providers: [
        ProductService,
        {
          provide: ProductRepository,
          useValue: mockRepository,
        },
      ],
    }).compile();

    service = module.get<ProductService>(ProductService);
    repository = module.get<ProductRepository>(ProductRepository);
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });

  describe('create', () => {
    it('should create a product', async () => {
      const input = {
        name: 'Test Product',
        description: 'A test product',
        price: 100,
        stock: 10,
      };

      const result = { id: '1', ...input };

      jest.spyOn(repository, 'create').mockReturnValue(input as any);
      jest.spyOn(repository, 'save').mockResolvedValue(result as any);

      expect(await service.create(input as any)).toEqual(result);
    });
  });

  describe('decreaseStock', () => {
    it('should throw error if insufficient stock', async () => {
      const product = { id: '1', stock: 5 };

      jest.spyOn(repository, 'findOne').mockResolvedValue(product as any);

      await expect(
        service.decreaseStock('1', 10),
      ).rejects.toThrow('Insufficient stock');
    });

    it('should decrease stock successfully', async () => {
      const product = { id: '1', stock: 10 };

      jest.spyOn(repository, 'findOne').mockResolvedValue(product as any);
      jest.spyOn(repository, 'update').mockResolvedValue({});

      await service.decreaseStock('1', 5);

      expect(repository.update).toHaveBeenCalledWith('1', { stock: 5 });
    });
  });
});
```

### Integration Tests (Module)

**File**: `src/product/product.module.integration.spec.ts`

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { TypeOrmModule } from '@nestjs/typeorm';
import { ProductModule } from './product.module';
import { Product } from './entities/product.entity';
import { ProductService } from './product.service';

describe('ProductModule Integration', () => {
  let service: ProductService;
  let module: TestingModule;

  beforeAll(async () => {
    module = await Test.createTestingModule({
      imports: [
        TypeOrmModule.forRoot({
          type: 'sqlite',
          database: ':memory:',
          entities: [Product],
          synchronize: true,
        }),
        ProductModule,
      ],
    }).compile();

    service = module.get<ProductService>(ProductService);
  });

  afterAll(() => module.close());

  it('should be defined', () => {
    expect(service).toBeDefined();
  });

  it('should create and retrieve a product', async () => {
    const input = {
      name: 'Test Product',
      description: 'A test product',
      price: 100,
      stock: 10,
    };

    const created = await service.create(input as any);
    expect(created.id).toBeDefined();

    const retrieved = await service.getOne({
      where: { id: created.id },
    });

    expect(retrieved.name).toEqual(input.name);
  });
});
```

### Run Tests

```bash
# Run all tests
yarn test

# Run specific test file
yarn test product.service.spec.ts

# Run with coverage
yarn test:cov

# Run unit tests only
yarn test:unit

# Run integration tests only
yarn test:integration

# Watch mode
yarn test:watch
```

---

## Database Migration

After creating a new entity, you need to create a database migration.

### Step 1: Generate Migration

```bash
yarn migration:generate src/common/database/migrations/CreateProductTable
```

This command compares your entities with the database and generates a migration file.

### Step 2: Review Generated Migration

**File**: `src/common/database/migrations/1702000000000-CreateProductTable.ts`

```typescript
import { MigrationInterface, QueryRunner, Table } from 'typeorm';

export class CreateProductTable1702000000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.createTable(
      new Table({
        name: 'product',
        columns: [
          {
            name: 'id',
            type: 'uuid',
            isPrimary: true,
            generationStrategy: 'uuid',
            default: 'uuid_generate_v4()',
          },
          {
            name: 'name',
            type: 'varchar',
            length: '255',
            isNullable: false,
          },
          {
            name: 'description',
            type: 'text',
            isNullable: false,
          },
          {
            name: 'price',
            type: 'decimal',
            precision: 10,
            scale: 2,
            isNullable: false,
          },
          {
            name: 'stock',
            type: 'int',
            default: 0,
          },
          {
            name: 'createdAt',
            type: 'timestamp with time zone',
            default: 'CURRENT_TIMESTAMP',
          },
          {
            name: 'updatedAt',
            type: 'timestamp with time zone',
            default: 'CURRENT_TIMESTAMP',
          },
        ],
      }),
    );
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.dropTable('product');
  }
}
```

### Step 3: Run Migration

```bash
yarn migration:run
```

### Useful Migration Commands

```bash
# Show migration status
yarn migration:show

# Create empty migration (manual)
yarn migration:create src/common/database/migrations/ManualMigration

# Revert last migration
yarn migration:revert
```

---

## Common Patterns & Best Practices

### 1. Error Handling

```typescript
import { BadRequestException, NotFoundException } from '@nestjs/common';

@Injectable()
export class ProductService {
  async getProductOrFail(id: string): Promise<Product> {
    const product = await this.productRepository.findOne({
      where: { id },
    });

    if (!product) {
      throw new NotFoundException(`Product with ID ${id} not found`);
    }

    return product;
  }

  async validatePrice(price: number): Promise<void> {
    if (price <= 0) {
      throw new BadRequestException('Price must be greater than 0');
    }
  }
}
```

### 2. Pagination

```typescript
@InputType()
export class PaginationInput {
  @Field(() => Number, { defaultValue: 1 })
  @IsPositive()
  page: number = 1;

  @Field(() => Number, { defaultValue: 10 })
  @IsPositive()
  @Max(100)
  limit: number = 10;
}

@ObjectType()
export class PaginatedResult<T> {
  @Field(() => [Product])
  data: Product[];

  @Field(() => Number)
  total: number;

  @Field(() => Number)
  page: number;

  @Field(() => Number)
  pageCount: number;
}

// In Service
getProductsPaginated(pagination: PaginationInput) {
  const skip = (pagination.page - 1) * pagination.limit;
  
  return this.productRepository.find({
    skip,
    take: pagination.limit,
  });
}
```

### 3. Sorting

```typescript
@InputType()
export class SortInput {
  @Field(() => String)
  @IsIn(['name', 'price', 'createdAt'])
  sortBy: string;

  @Field(() => String, { defaultValue: 'ASC' })
  @IsIn(['ASC', 'DESC'])
  order: 'ASC' | 'DESC' = 'ASC';
}

// In Resolver
@Query(() => [Product])
getProductsSorted(
  @Args('sort') sort: SortInput,
) {
  return this.productService.getMany({
    order: { [sort.sortBy]: sort.order },
  });
}
```

### 4. Filtering

```typescript
@InputType()
export class FilterProductInput {
  @Field(() => String, { nullable: true })
  @IsOptional()
  name?: string;

  @Field(() => Number, { nullable: true })
  @IsOptional()
  @IsPositive()
  minPrice?: number;

  @Field(() => Number, { nullable: true })
  @IsOptional()
  @IsPositive()
  maxPrice?: number;

  @Field(() => Boolean, { nullable: true })
  @IsOptional()
  isActive?: boolean;
}

// In Service
filterProducts(filter: FilterProductInput) {
  const where: FindOptionsWhere<Product> = {};

  if (filter.name) {
    where.name = ILike(`%${filter.name}%`);
  }

  if (filter.minPrice) {
    where.price = MoreThanOrEqual(filter.minPrice);
  }

  if (filter.maxPrice) {
    where.price = LessThanOrEqual(filter.maxPrice);
  }

  if (filter.isActive !== undefined) {
    where.isActive = filter.isActive;
  }

  return this.productRepository.find({ where });
}
```

### 5. Transaction Handling

```typescript
import { DataSource } from 'typeorm';

@Injectable()
export class ProductService {
  constructor(
    private dataSource: DataSource,
    private productRepository: ProductRepository,
    private inventoryService: InventoryService,
  ) {}

  async purchaseProduct(productId: string, quantity: number) {
    const queryRunner = this.dataSource.createQueryRunner();
    await queryRunner.connect();
    await queryRunner.startTransaction();

    try {
      // Decrease stock
      await this.productRepository.update(productId, {
        stock: () => `stock - ${quantity}`,
      });

      // Update inventory
      await this.inventoryService.recordSale(productId, quantity);

      await queryRunner.commitTransaction();
    } catch (error) {
      await queryRunner.rollbackTransaction();
      throw error;
    } finally {
      await queryRunner.release();
    }
  }
}
```

### 6. Soft Deletes

```typescript
import { DeleteDateColumn } from 'typeorm';

@ObjectType()
@Entity()
export class Product {
  @Field(() => ID)
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Field(() => String)
  @Column()
  name: string;

  @Field(() => Date, { nullable: true })
  @DeleteDateColumn()
  deletedAt?: Date;
}

// Auto-excludes soft-deleted records in queries
// To include deleted records:
this.productRepository.find({
  withDeleted: true,
});

// Permanently delete:
this.productRepository.remove(product);
```

---

## Quick Reference Commands

```bash
# Generate new feature (interactive)
yarn g

# Format code
yarn format

# Lint and fix
yarn lint:fix

# Run tests
yarn test

# Run integration tests
yarn test:integration

# Generate database migration
yarn migration:generate src/common/database/migrations/YourMigration

# Show pending migrations
yarn migration:show

# Apply migrations
yarn migration:run

# Revert last migration
yarn migration:revert

# Start in development
yarn dev

# Build for production
yarn build

# Start production server
yarn start
```

---

## Directory Structure After Adding Product Feature

```
src/
├── app.module.ts                    (Updated: ProductModule imported)
├── product/                         (NEW)
│   ├── entities/
│   │   └── product.entity.ts
│   ├── inputs/
│   │   └── product.input.ts
│   ├── product.module.ts
│   ├── product.resolver.ts
│   ├── product.service.ts
│   ├── product.repository.ts
│   ├── product.module.integration.spec.ts
│   ├── product.resolver.spec.ts
│   └── product.service.spec.ts
├── user/                            (Existing)
├── auth/                            (Existing)
└── ...
```

---

## Troubleshooting

### Issue: "Cannot find module"

**Solution**: Make sure the module is imported in `app.module.ts`

### Issue: "Entity not registered"

**Solution**: Check that `@Entity()` decorator is present on the class

### Issue: "Repository not found"

**Solution**: Ensure repository extends `ExtendedRepository` and is decorated with `@CustomRepository()`

### Issue: "GraphQL query returns null"

**Solution**: Add `@Field()` decorators to all fields you want to expose

### Issue: "TypeORM migration fails"

**Solution**: Run `yarn migration:generate` to auto-generate from entities, or create manually and ensure syntax is correct

---

**Happy coding! 🚀**

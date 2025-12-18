# AFORSY Backend Services Architecture - NestJS Stack

Complete documentation for rewriting backend using **NestJS + GraphQL + TypeORM + PostgreSQL**.

### Tech Stack
- **Framework:** NestJS with GraphQL
- **ORM:** TypeORM with PostgreSQL
- **Queue:** BullMQ with Redis
- **API:** GraphQL Queries & Mutations (REST fallback)
- **Auth:** JWT (if needed)
- **File Storage:** Local filesystem or S3

---

## 📋 SEQUENTIAL REDEVELOPMENT ROADMAP - NestJS SPECIFIC

Follow this step-by-step guide to rewrite the backend sequentially. Each phase builds on previous phases.

### Phase 1: Foundation & Core Setup (Week 1)
**Goal:** Set up NestJS project with TypeORM, PostgreSQL, and configuration

#### Step 1.1: NestJS Project Setup
- [ ] Create NestJS project: `nest new aforsy-backend`
- [ ] Create folder structure:
  ```
  src/
    common/         # Shared: filters, decorators, guards
    config/         # Configuration & environment
    database/       # TypeORM setup & migrations
    modules/        # Feature modules
      documents/
      evaluations/
      cv-matcher/
      jobs/
    services/       # Business logic services
    utils/          # Helpers: logger, retry, validators
  ```
- [ ] Install dependencies:
  ```bash
  npm install @nestjs/graphql @apollo/server graphql
  npm install typeorm @nestjs/typeorm pg
  npm install bull @nestjs/bull
  npm install @nestjs/config dotenv
  npm install class-validator class-transformer
  ```

#### Step 1.2: TypeORM & PostgreSQL Configuration
- [ ] Create `src/config/typeorm.config.ts`:
  ```typescript
  import { TypeOrmModuleOptions } from '@nestjs/typeorm';
  import { ConfigService } from '@nestjs/config';
  
  export const getTypeOrmConfig = (configService: ConfigService): TypeOrmModuleOptions => ({
    type: 'postgres',
    host: configService.get('DB_HOST'),
    port: configService.get('DB_PORT'),
    username: configService.get('DB_USERNAME'),
    password: configService.get('DB_PASSWORD'),
    database: configService.get('DB_NAME'),
    entities: [__dirname + '/../entities/*.entity{.ts,.js}'],
    synchronize: configService.get('NODE_ENV') === 'development',
    migrations: [__dirname + '/../database/migrations/*{.ts,.js}'],
    logging: configService.get('DB_LOGGING'),
  });
  ```
- [ ] Configure `.env` file with PostgreSQL connection
- [ ] Create TypeORM connection in `app.module.ts`
- [ ] Test database connection

#### Step 1.3: Redis & Queue Configuration
- [ ] Create `src/config/redis.config.ts` for BullMQ
- [ ] Setup BullModule in AppModule
- [ ] Configure `.env` with Redis URL
- [ ] Test Redis connection

#### Step 1.4: Error Handling & Utilities
- [ ] Create `src/common/filters/http-exception.filter.ts` - global error handler
- [ ] Create `src/utils/logger.ts` - logging service
- [ ] Create `src/utils/retry.ts` - retry with exponential backoff
- [ ] Create `src/utils/validators.ts` - validation helpers
- [ ] Create `src/common/exceptions/app.error.ts` - custom exceptions

#### Step 1.5: GraphQL Setup
- [ ] Configure GraphQL in `app.module.ts`:
  ```typescript
  GraphQLModule.forRoot<ApolloDriverConfig>({
    driver: ApolloDriver,
    autoSchemaFile: 'schema.gql',
    playground: true,
  })
  ```
- [ ] Test GraphQL playground at `/graphql`

**Deliverable:** NestJS app running, PostgreSQL & Redis connected, GraphQL playground available

---

### Phase 2: TypeORM Entities & Database (Week 1)
**Goal:** Create all database entities and migrations

#### Step 2.1: Create TypeORM Entities
- [ ] Create `src/entities/document.entity.ts`:
  ```typescript
  @Entity('documents')
  export class Document {
    @PrimaryGeneratedColumn('uuid')
    id: string;
    
    @Column()
    filename: string;
    
    @Column()
    originalName: string;
    
    @Column()
    mimeType: string;
    
    @Column()
    path: string;
    
    @Column('int')
    size: number;
    
    @Column()
    codeId: string;
    
    @Column({ enum: ['cv', 'project'] })
    type: string;
    
    @Column('text', { nullable: true })
    content: string;
    
    @CreateDateColumn()
    createdAt: Date;
    
    @UpdateDateColumn()
    updatedAt: Date;
  }
  ```
  
- [ ] Create `src/entities/evaluation.entity.ts`:
  ```typescript
  @Entity('evaluations')
  export class Evaluation {
    @PrimaryGeneratedColumn('uuid')
    id: string;
    
    @Column('uuid')
    cvDocumentId: string;
    
    @Column('uuid')
    jobDescriptionId: string;
    
    @Column()
    candidateName: string;
    
    @Column()
    codeId: string;
    
    @Column({ enum: ['queued', 'processing', 'completed', 'failed'] })
    status: string;
    
    @Column('jsonb', { nullable: true })
    result: Record<string, any>;
    
    @Column({ nullable: true })
    error: string;
    
    @CreateDateColumn()
    createdAt: Date;
    
    @UpdateDateColumn()
    updatedAt: Date;
  }
  ```
  
- [ ] Create `src/entities/cv-matcher.entity.ts`:
  ```typescript
  @Entity('cv_matchers')
  export class CVMatcher {
    @PrimaryGeneratedColumn('uuid')
    id: string;
    
    @Column('uuid')
    cvDocumentId: string;
    
    @Column()
    codeId: string;
    
    @Column({ enum: ['queued', 'processing', 'completed', 'failed'] })
    status: string;
    
    @Column('jsonb', { nullable: true })
    result: Record<string, any>;
    
    @Column({ nullable: true })
    error: string;
    
    @CreateDateColumn()
    createdAt: Date;
    
    @UpdateDateColumn()
    updatedAt: Date;
  }
  ```
  
- [ ] Create `src/entities/job-description.entity.ts`:
  ```typescript
  @Entity('job_descriptions')
  export class JobDescription {
    @PrimaryGeneratedColumn('uuid')
    id: string;
    
    @Column()
    title: string;
    
    @Column('text')
    requirements: string;
    
    @Column('jsonb')
    scoringWeights: Record<string, number>;
    
    @CreateDateColumn()
    createdAt: Date;
    
    @UpdateDateColumn()
    updatedAt: Date;
  }
  ```

#### Step 2.2: Create TypeORM Repositories
- [ ] Create `src/modules/documents/document.repository.ts` extending Repository
- [ ] Create `src/modules/evaluations/evaluation.repository.ts` extending Repository
- [ ] Create `src/modules/cv-matcher/cv-matcher.repository.ts` extending Repository
- [ ] Create `src/modules/jobs/job-description.repository.ts` extending Repository

#### Step 2.3: Database Migrations
- [ ] Generate migration: `npx typeorm migration:generate src/database/migrations/CreateInitialTables`
- [ ] Verify migration SQL
- [ ] Run migration: `npx typeorm migration:run`

**Deliverable:** PostgreSQL database ready with all entities and relationships

---

### Phase 3: Document Module - NestJS Service & Resolver (Week 1-2)
**Goal:** Build document storage with NestJS service and GraphQL resolver

#### Step 3.1: Document Service
- [ ] Create `src/modules/documents/document.service.ts`:
  ```typescript
  @Injectable()
  export class DocumentService {
    constructor(
      @InjectRepository(Document)
      private documentRepository: Repository<Document>,
    ) {}
    
    async saveDocument(
      fileData: Express.Multer.File,
      type: 'cv' | 'project',
      codeId: string,
      content?: string,
    ): Promise<Document> {
      const document = this.documentRepository.create({
        filename: fileData.filename,
        originalName: fileData.originalname,
        mimeType: fileData.mimetype,
        path: fileData.path,
        size: fileData.size,
        codeId,
        type,
        content,
      });
      return this.documentRepository.save(document);
    }
    
    async getDocument(id: string): Promise<Document> {
      return this.documentRepository.findOne({ where: { id } });
    }
    
    async deleteDocument(id: string): Promise<void> {
      await this.documentRepository.delete(id);
    }
  }
  ```

#### Step 3.2: Document GraphQL Resolver
- [ ] Create `src/modules/documents/dto/document.type.ts`:
  ```typescript
  @ObjectType()
  export class DocumentType {
    @Field()
    id: string;
    
    @Field()
    filename: string;
    
    @Field()
    originalName: string;
    
    @Field()
    mimeType: string;
    
    @Field()
    path: string;
    
    @Field(() => Int)
    size: number;
    
    @Field()
    codeId: string;
    
    @Field()
    type: string;
    
    @Field({ nullable: true })
    content: string;
    
    @Field()
    createdAt: Date;
  }
  ```

- [ ] Create `src/modules/documents/document.resolver.ts`:
  ```typescript
  @Resolver(() => DocumentType)
  export class DocumentResolver {
    constructor(private documentService: DocumentService) {}
    
    @Mutation(() => DocumentType)
    async uploadDocument(
      @Args('file') file: Express.Multer.File,
      @Args('type') type: 'cv' | 'project',
      @Args('codeId') codeId: string,
    ): Promise<DocumentType> {
      return this.documentService.saveDocument(file, type, codeId);
    }
    
    @Query(() => DocumentType)
    async getDocument(@Args('id') id: string): Promise<DocumentType> {
      return this.documentService.getDocument(id);
    }
  }
  ```

#### Step 3.3: Document Module
- [ ] Create `src/modules/documents/document.module.ts`:
  ```typescript
  @Module({
    imports: [TypeOrmModule.forFeature([Document])],
    providers: [DocumentService, DocumentResolver],
    exports: [DocumentService],
  })
  export class DocumentModule {}
  ```

#### Step 3.4: Parser Service
- [ ] Create `src/services/parser.service.ts` (same as before, no changes)

**Deliverable:** Can upload and retrieve documents via GraphQL

---

### Phase 4: Parser Service (Week 2)
**Goal:** File parsing service (independent of NestJS)

#### Step 4.1: Parser Service
- [ ] Create `src/services/parser.service.ts`:
  ```typescript
  @Injectable()
  export class ParserService {
    async parseFile(filePath: string, mimeType: string): Promise<string> {
      switch (mimeType) {
        case 'application/pdf':
          return this.parsePDF(filePath);
        case 'application/vnd.openxmlformats-officedocument.wordprocessingml.document':
          return this.parseDOCX(filePath);
        case 'text/plain':
          return this.parseTXT(filePath);
        default:
          throw new BadRequestException('Unsupported file type');
      }
    }
    
    private async parsePDF(filePath: string): Promise<string> {
      const dataBuffer = await fs.readFile(filePath);
      const data = await pdf(dataBuffer);
      return data.text;
    }
    
    private async parseDOCX(filePath: string): Promise<string> {
      const result = await mammoth.extractRawText({ path: filePath });
      return result.value;
    }
    
    private async parseTXT(filePath: string): Promise<string> {
      return await fs.readFile(filePath, 'utf-8');
    }
  }
  ```

**Deliverable:** Parser service ready for integration

---

### Phase 5: BullMQ Queue Module - NestJS (Week 2)
**Goal:** Set up BullMQ with NestJS for async job processing

#### Step 5.1: Queue Service
- [ ] Create `src/services/queue.service.ts`:
  ```typescript
  @Injectable()
  export class QueueService {
    constructor(
      @InjectQueue('evaluation-queue')
      private evaluationQueue: Queue,
      @InjectQueue('cv-matcher-queue')
      private cvMatcherQueue: Queue,
      @InjectRepository(Evaluation)
      private evaluationRepository: Repository<Evaluation>,
      @InjectRepository(CVMatcher)
      private cvMatcherRepository: Repository<CVMatcher>,
    ) {}
    
    async addEvaluationJob(data: any, codeId: string) {
      const evaluation = this.evaluationRepository.create({
        ...data,
        codeId,
        status: 'queued',
      });
      await this.evaluationRepository.save(evaluation);
      
      const job = await this.evaluationQueue.add('evaluate', {
        evaluationId: evaluation.id,
        ...data,
      });
      
      return { id: evaluation.id, jobId: job.id };
    }
    
    async addCVMatcher(data: any, codeId: string) {
      const matcher = this.cvMatcherRepository.create({
        ...data,
        codeId,
        status: 'queued',
      });
      await this.cvMatcherRepository.save(matcher);
      
      const job = await this.cvMatcherQueue.add('cv-matcher', {
        matcherId: matcher.id,
        ...data,
      });
      
      return { id: matcher.id, jobId: job.id };
    }
    
    async getJob(jobId: string) {
      return this.evaluationQueue.getJob(jobId);
    }
    
    async getCVMatcherJob(jobId: string) {
      return this.cvMatcherQueue.getJob(jobId);
    }
  }
  ```

#### Step 5.2: Evaluation Queue Consumer
- [ ] Create `src/modules/evaluations/evaluation.consumer.ts`:
  ```typescript
  @Processor('evaluation-queue')
  export class EvaluationConsumer {
    constructor(private evaluationService: EvaluationService) {}
    
    @Process('evaluate')
    async handleEvaluation(job: Job) {
      try {
        const result = await this.evaluationService.processEvaluation(job.data);
        return result;
      } catch (error) {
        throw error;
      }
    }
  }
  ```

#### Step 5.3: CV Matcher Queue Consumer
- [ ] Create `src/modules/cv-matcher/cv-matcher.consumer.ts`:
  ```typescript
  @Processor('cv-matcher-queue')
  export class CVMatcherConsumer {
    constructor(private cvMatcherService: CVMatcherService) {}
    
    @Process('cv-matcher')
    async handleCVMatcher(job: Job) {
      try {
        const result = await this.cvMatcherService.processCvMatcher(job.data);
        return result;
      } catch (error) {
        throw error;
      }
    }
  }
  ```

#### Step 5.4: Queue Module
- [ ] Create `src/modules/queue/queue.module.ts`:
  ```typescript
  @Module({
    imports: [
      BullModule.registerQueue(
        { name: 'evaluation-queue' },
        { name: 'cv-matcher-queue' },
      ),
      TypeOrmModule.forFeature([Evaluation, CVMatcher]),
    ],
    providers: [QueueService, EvaluationConsumer, CVMatcherConsumer],
    exports: [QueueService],
  })
  export class QueueModule {}
  ```

#### Step 5.5: Register in AppModule
- [ ] Import BullModule and QueueModule in `app.module.ts`
- [ ] Configure Redis connection for BullMQ

**Deliverable:** BullMQ queues integrated with NestJS, workers ready to process jobs

---

### Phase 6: LLM Service - NestJS (Week 2-3)
**Goal:** OpenAI integration with fallback mock mode

#### Step 6.1: OpenAI Service
- [ ] Create `src/services/openai.service.ts`:
  ```typescript
  @Injectable()
  export class OpenAIService {
    private client: OpenAI;
    private isEnabled: boolean;
    
    constructor(private configService: ConfigService) {
      this.isEnabled = !!this.configService.get('OPENAI_API_KEY');
      if (this.isEnabled) {
        this.client = new OpenAI({
          apiKey: this.configService.get('OPENAI_API_KEY'),
        });
      }
    }
    
    async completion(
      prompt: string,
      options?: {
        temperature?: number;
        maxTokens?: number;
        systemPrompt?: string;
      },
    ): Promise<string> {
      if (!this.isEnabled) return this.mockCompletion(prompt);
      
      const messages: OpenAI.ChatCompletionMessageParam[] = [];
      if (options?.systemPrompt) {
        messages.push({ role: 'system', content: options.systemPrompt });
      }
      messages.push({ role: 'user', content: prompt });
      
      const completion = await retryWithBackoff(async () => {
        return await this.client.chat.completions.create({
          model: this.configService.get('OPENAI_MODEL'),
          messages,
          temperature: options?.temperature ?? 0.7,
          max_tokens: options?.maxTokens ?? 2000,
        });
      });
      
      return completion.choices[0]?.message?.content || '';
    }
    
    async generateEmbedding(text: string): Promise<number[]> {
      if (!this.isEnabled) return this.mockEmbedding(text);
      
      const response = await retryWithBackoff(async () => {
        return await this.client.embeddings.create({
          model: 'text-embedding-3-small',
          input: text,
        });
      });
      
      return response.data[0].embedding;
    }
    
    private mockCompletion(prompt: string): string {
      if (prompt.includes('extract') && prompt.includes('CV')) {
        return JSON.stringify({
          skills: ['Node.js', 'TypeScript', 'NestJS'],
          experience_years: 5,
        });
      }
      return 'Mock response';
    }
    
    private mockEmbedding(text: string): number[] {
      const mockDimension = 1536;
      const embedding = new Array(mockDimension);
      for (let i = 0; i < mockDimension; i++) {
        embedding[i] = Math.sin((text.length + i) * 0.1) * 0.5;
      }
      return embedding;
    }
  }
  ```

**Deliverable:** OpenAI service ready for LLM operations

---

### Phase 7: Scoring Service (Week 3)
**Goal:** Calculate and generate feedback

#### Step 7.1: Scoring Methods
- [ ] Implement `calculateOverallCVScore()` - convert match rate to percentage
- [ ] Implement `calculateOverallProjectScore()` - weighted average calculation:
  - Correctness: 30%
  - Code Quality: 25%
  - Resilience: 20%
  - Documentation: 15%
  - Creativity: 10%

#### Step 7.2: Feedback Generation
- [ ] Implement `generateDetailedFeedback()`:
  - Check all score categories
  - Generate strengths (score >= 4)
  - Generate improvements (score <= 3)
  - Generate recommendations (actionable advice)
  - Return { strengths, improvements, recommendations }

**Deliverable:** Can generate scores and feedback

---

### Phase 8: Vector Database Service (Week 3-4)
**Goal:** Semantic search capability

#### Step 8.1: VectorDB Service - Core
- [ ] Create VectorDB service class
- [ ] Initialize in-memory store (Map structure)
- [ ] Implement `reduceDimensions()` helper:
  - Reduce 1536D to 384D via averaging
  - Normalize using L2 normalization
- [ ] Implement `cosineSimilarity()` - calculate vector similarity

#### Step 8.2: Upsert Documents
- [ ] Implement `upsertDocuments()`:
  - Generate embeddings using OpenAI service
  - Reduce dimensions
  - Try uploading to Pinecone
  - Fallback to in-memory store if Pinecone unavailable

#### Step 8.3: Search
- [ ] Implement `search()`:
  - Generate query embedding
  - Reduce to 384D
  - Search Pinecone or in-memory
  - Apply filters if provided
  - Sort by similarity
  - Return top K results
- [ ] Implement `matchesFilter()` - check metadata filters

**Deliverable:** Can store and search documents semantically

---

### Phase 9: CV Evaluator Service (Week 4)
**Goal:** Complete CV evaluation workflow

#### Step 9.1: CV Evaluator
- [ ] Implement `evaluate()` method:
  1. Fetch CV document from DB
  2. Fetch job description from DB
  3. Call `LLMChains.extractCVInfo()` - parse CV
  4. Call `VectorDBService.search()` - get context
  5. Call `LLMChains.evaluateCV()` - score CV
  6. Call `ScoringService.calculateScore()` - compute final score
  7. Call `ScoringService.generateDetailedFeedback()` - create feedback
  8. Return comprehensive evaluation object

**Deliverable:** Can evaluate CVs against jobs

---

### Phase 10: Evaluation Service (Week 4)
**Goal:** Main orchestrator for both evaluation and matching

#### Step 10.1: Process Evaluation
- [ ] Implement `processEvaluation()` - main CV evaluation workflow:
  1. Update Evaluation status to "processing"
  2. Fetch job description
  3. Call CVEvaluator.evaluate()
  4. Call LLMChains.generateFinalSummary()
  5. Compile finalResult object
  6. Update Evaluation status to "completed"
  7. Handle errors → update status to "failed"

#### Step 10.2: Process CV Matcher
- [ ] Implement `processCvMatcher()` - CV matching workflow:
  1. Update CVMatcher status to "processing"
  2. Fetch CV document
  3. Parse file → extract text
  4. Call LLMChains.extractCVToJSON()
  5. Call LLMChains.RoleSuggestion()
  6. Call ScrapingService.FindJobs() (stub for now)
  7. Call ScrapingService.matchWithJobs() (stub for now)
  8. Call LLMChains.SummaryRecommendation()
  9. Compile final result
  10. Update CVMatcher status to "completed"

**Deliverable:** Can process complete evaluation and matching workflows

---

### Phase 11: Queue Workers & Integration (Week 4-5)
**Goal:** Connect queue jobs to service processors

#### Step 11.1: Setup Evaluation Worker
- [ ] Create worker processor callback for `evaluation-queue`
- [ ] Worker calls `EvaluationService.processEvaluation()`
- [ ] Initialize worker in app startup

#### Step 11.2: Setup CV Matcher Worker
- [ ] Create worker processor callback for `cv-matcher-queue`
- [ ] Worker calls `EvaluationService.processCvMatcher()`
- [ ] Initialize worker in app startup

**Deliverable:** Queue jobs automatically trigger service processors

---

### Phase 12: API Endpoints & Controllers (Week 5)
**Goal:** Create REST API to trigger services

#### Step 12.1: Upload Controller
- [ ] Create endpoint to upload CV document
- [ ] Call DocumentService.saveDocument()
- [ ] Return document info

#### Step 12.2: Evaluation Controller
- [ ] Create endpoint to start evaluation
- [ ] Call QueueService.addEvaluationJob()
- [ ] Return job ID and evaluation ID

#### Step 12.3: CV Matcher Controller
- [ ] Create endpoint to start CV matching
- [ ] Call QueueService.addCVMatcher()
- [ ] Return job ID and matcher ID

#### Step 12.4: Status Endpoints
- [ ] Create endpoint to check evaluation status
- [ ] Create endpoint to check CV matcher status
- [ ] Query database for result

**Deliverable:** Complete REST API for all operations

---

### Phase 13: Testing & Refinement (Week 5)
**Goal:** Verify everything works end-to-end

#### Step 13.1: Unit Tests
- [ ] Test each service method independently
- [ ] Test error handling
- [ ] Test fallback mechanisms

#### Step 13.2: Integration Tests
- [ ] Test complete workflow: upload → queue → process → result
- [ ] Test with mock OpenAI mode
- [ ] Test with real OpenAI API

#### Step 13.3: Production Readiness
- [ ] Add comprehensive logging
- [ ] Add monitoring/health checks
- [ ] Document API endpoints
- [ ] Performance testing

**Deliverable:** Production-ready backend

---

## Implementation Dependency Graph

```
Foundation (Phase 1-2)
    ↓
    ├─→ Document Service (Phase 3)
    │   ├─→ Parser Service (Phase 3)
    │   └─→ CV Evaluator (Phase 9)
    │       ├─→ Scoring Service (Phase 7)
    │       └─→ VectorDB Service (Phase 8)
    │
    ├─→ Queue Service (Phase 4)
    │   └─→ Workers (Phase 11)
    │       ├─→ Evaluation Service (Phase 10)
    │       └─→ OpenAI Service (Phase 5)
    │           └─→ LLM Chains (Phase 6)
    │
    └─→ API Endpoints (Phase 12)
        └─→ Controllers call services

```

---

## Daily Development Checklist Template

Use this template each day to track progress:

```
## Day X - Phase Y: [Phase Name]

### Planned Tasks
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

### Completed
- [x] Task 1
- [ ] Task 2

### Issues Encountered
- Issue 1: Description and solution

### Tomorrow's Focus
- Task 2
- Task 3
```

---

---

## 1. DOCUMENT SERVICE

**File:** `src/services/document.service.ts`

### Purpose

Handles document storage and retrieval (CVs, projects, job descriptions).

### Methods

#### `saveDocument(fileData: Express.Multer.File, type: 'cv' | 'project', codeId: string, content?: string): Promise<IDocument>`

- **Input:**
  - `fileData` - File upload object (Multer)
  - `type` - Document type: "cv" or "project"
  - `codeId` - Associated user code identifier
  - `content` - Optional parsed text content
- **Output:** `IDocument` (saved document record)
- **Process:**
  1. Create new Document model instance
  2. Store: filename, originalName, mimeType, path, size, code_id, type, content
  3. Save to MongoDB
  4. Return saved document

#### `getDocument(id: string): Promise<IDocument | null>`

- **Input:** Document MongoDB ID
- **Output:** Document object or null if not found
- **Process:** Query MongoDB by ID

#### `deleteDocument(id: string): Promise<void>`

- **Input:** Document MongoDB ID
- **Process:** Delete document from MongoDB by ID

### Dependencies

- MongoDB (Document model)
- Multer file upload middleware

---

## 2. PARSER SERVICE

**File:** `src/services/parser.service.ts`

### Purpose

Extracts text content from different file formats (PDF, DOCX, TXT).

### Methods

#### `parseFile(filePath: string, mimeType: string): Promise<string>`

- **Input:**
  - `filePath` - Full file path
  - `mimeType` - File MIME type
- **Output:** Extracted text string
- **Process:** Route to appropriate parser based on MIME type
- **Error Handling:** Throws error for unsupported types

#### Supported Formats:

1. **PDF** (`application/pdf`)

   - Library: `pdf-parse`
   - Process: Read binary, extract text

2. **DOCX** (`application/vnd.openxmlformats-officedocument.wordprocessingml.document`)

   - Library: `mammoth`
   - Process: Extract raw text from Word document

3. **TXT** (`text/plain`)
   - Process: Direct file read as UTF-8

### Dependencies

- `pdf-parse` - PDF parsing
- `mammoth` - DOCX parsing
- `fs/promises` - File system access

---

## 3. QUEUE SERVICE

**File:** `src/services/queue.service.ts`

### Purpose

Manages Redis BullMQ job queues for async processing (evaluations, CV matching).

### Classes & Methods

#### Constructor

- **Initialize Redis Connection** from `config.database.redisUrl`
- **Create 2 Queues:**
  1. `evaluation-queue` - CV evaluation jobs
  2. `cv-matcher-queue` - CV matching jobs
- **Queue Options:**
  - Max retries: 3
  - Backoff: Exponential (5000ms)
  - Auto-complete removal: 1 hour / 100 count
  - Auto-fail removal: 24 hours

#### `addEvaluationJob(data: EvaluationRequest, code: string): Promise<{id: string, jobId: string}>`

- **Input:**
  - `data` - EvaluationRequest object
  - `code` - User code identifier
- **Process:**
  1. Find code in database to get codeId
  2. Create Evaluation record with status "queued"
  3. Add job to `evaluation-queue`
  4. Return evaluation ID and job ID
- **Output:** `{id: evaluationId, jobId: bullJobId}`

#### `initializeEvaluationWorker(processor: (job: Job) => Promise<any>): void`

- **Input:** Job processor function
- **Process:**
  1. Create Worker for `evaluation-queue`
  2. Set concurrency to 5
  3. Attach event listeners (completed, failed)

#### `addCVMatcher(data: CVMatcherRequest, codeId: string): Promise<{id: string, jobId: string}>`

- **Input:**
  - `data` - CV matcher request
  - `codeId` - User code ID
- **Process:**
  1. Create CVMatcher record with status "queued"
  2. Add job to `cv-matcher-queue`
  3. Return matcher ID and job ID

#### `initializeCVMatcherWorker(processor: (job: Job) => Promise<any>): void`

- **Input:** Job processor function
- **Process:**
  1. Create Worker for `cv-matcher-queue`
  2. Set concurrency to 10

#### `getJob(jobId: string): Promise<Job>`

- Get evaluation job details

#### `getCVMatcherJob(jobId: string): Promise<Job>`

- Get CV matcher job details

#### `getJobCounts(): Promise<QueueCounts>`

- Get evaluation queue statistics

#### `getCVMatcherJobCounts(): Promise<QueueCounts>`

- Get CV matcher queue statistics

#### `close(): Promise<void>`

- Gracefully close all queues, workers, and events

### Dependencies

- BullMQ (job queue)
- Redis (queue backend)
- MongoDB (Evaluation, CVMatcher models)

---

## 4. EVALUATION SERVICE

**File:** `src/services/evaluation/evaluation.service.ts`

### Purpose

Main orchestrator for CV evaluation and CV matching workflows.

### Methods

#### `processEvaluation(data: any): Promise<any>`

- **Input:**
  - `evaluationId` - Evaluation record ID
  - `cvDocumentId` - CV document ID
  - `projectDocumentId` - Project document ID (optional)
  - `jobDescriptionId` - Job description ID
- **Output:** Final evaluation result object
- **Process:**
  1. Update evaluation status to "processing"
  2. Fetch job description (for scoring weights)
  3. Evaluate CV using CVEvaluator
  4. Generate final summary using LLM
  5. Compile final result with scores and recommendations
  6. Update evaluation status to "completed"
  7. Handle errors and update status to "failed"

#### `processCvMatcher(data: any): Promise<any>`

- **Input:**
  - `cvMatcherId` - CV matcher record ID
  - `cvDocumentId` - CV document ID
- **Output:** CV matcher result with job suggestions
- **Process:**
  1. Update matcher status to "processing"
  2. Fetch CV document
  3. Parse CV text content
  4. Extract CV structured JSON
  5. Suggest suitable roles
  6. Scrape job listings
  7. Match CV with available jobs
  8. Generate summary recommendations
  9. Compile final result
  10. Update matcher status to "completed"

### Dependencies

- CV Evaluator
- LLM Chains
- Document model
- JobDescription model
- VectorDB service
- Scraping service
- Parser service

---

## 5. CV EVALUATOR

**File:** `src/services/evaluation/cv.evaluator.ts`

### Purpose

Evaluates CV against job requirements.

### Methods

#### `evaluate(cvDocumentId: string, jobDescriptionId: string): Promise<any>`

- **Input:**
  - `cvDocumentId` - CV MongoDB ID
  - `jobDescriptionId` - Job description MongoDB ID
- **Output:** Evaluation object with scores and feedback
- **Process:**
  1. Fetch CV document
  2. Fetch job description
  3. Extract CV information using LLM chains
  4. Search vector DB for relevant context
  5. Evaluate CV against job requirements
  6. Calculate weighted score using scoring service
  7. Generate detailed feedback
  8. Return comprehensive evaluation

### Dependencies

- Document model
- JobDescription model
- LLM Chains
- Scoring Service
- VectorDB Service

---

## 6. SCORING SERVICE

**File:** `src/services/evaluation/scoring.service.ts`

### Purpose

Calculates weighted scores and generates detailed feedback.

### Methods

#### `calculateOverallCVScore(rawMatchRate?: number): number`

- **Input:** Raw match rate (0-1)
- **Output:** Final percentage score (0-100)
- **Formula:** `rawMatchRate * 20`

#### `calculateOverallProjectScore(scores: Partial<DetailedScores>): number`

- **Input:** Partial scores object
- **Output:** Weighted average (1-5 scale)
- **Weights:**
  - Correctness: 30%
  - Code Quality: 25%
  - Resilience: 20%
  - Documentation: 15%
  - Creativity: 10%

#### `generateDetailedFeedback(scores: DetailedScores): {strengths, improvements, recommendations}`

- **Input:** Detailed scores object
- **Output:** Structured feedback
- **Process:**
  1. Check each score category (technicalSkillsMatch, experienceLevel, etc.)
  2. Generate strengths (score >= 4)
  3. Generate improvements (score = 3 or <= 2)
  4. Generate recommendations (actionable suggestions)

### Score Categories Evaluated:

- Technical Skills Match (CV)
- Experience Level (CV)
- Relevant Achievements (CV)
- Cultural Fit (CV)
- Correctness (Project)
- Code Quality (Project)
- Resilience (Project)
- Documentation (Project)
- Creativity (Project)

---

## 7. OPENAI SERVICE (LLM)

**File:** `src/services/llm/openai.service.ts`

### Purpose

Handles all OpenAI API interactions with fallback mock mode.

### Configuration

- **API Key:** From environment (`OPENAI_API_KEY`)
- **Model:** Configurable (default: `gpt-3.5-turbo`)
- **Temperature:** 0.7 (default)
- **Max Tokens:** 2000 (default)
- **Retries:** 3 attempts with exponential backoff

### Methods

#### `completion(prompt: string, options?: {...}): Promise<string>`

- **Input:**
  - `prompt` - User message
  - `options` (optional):
    - `temperature` - Randomness (0-1)
    - `maxTokens` - Response length limit
    - `systemPrompt` - System message for context
- **Output:** LLM response string
- **Process:**
  1. Check if API enabled
  2. If disabled, return mock response
  3. Build messages array (system + user)
  4. Call OpenAI API with retry logic
  5. Return completion text
  6. Handle rate limits and errors

#### `generateEmbedding(text: string): Promise<number[]>`

- **Input:** Text to embed
- **Output:** Embedding vector (1536 dimensions for text-embedding-3-small)
- **Model:** `text-embedding-3-small`
- **Process:**
  1. Call OpenAI embeddings API
  2. Return embedding array
  3. Mock mode returns consistent pseudo-random vectors

#### Mock Mode (No API Key)

- Returns predefined JSON for CV extraction
- Returns simple echo responses for other prompts
- Generates consistent pseudo-random embeddings

### Dependencies

- OpenAI SDK

---

## 8. LLM CHAINS SERVICE

**File:** `src/services/llm/chains.ts`

### Purpose

Orchestrates multi-step LLM operations with prompts and JSON parsing.

### Methods

#### `extractCVInfo(cvContent: string): Promise<CVExtractedInfo>`

- **Temperature:** 0.1 (deterministic)
- **Returns:** Parsed CV object with:
  - name, email
  - skills (array)
  - experience_years
  - experiences (array with company, position, duration, description)
  - education (array with institution, degree, year)
  - projects (array)

#### `evaluateCV(cvInfo: CVExtractedInfo, jobRequirements: any): Promise<any>`

- **Temperature:** 0.3
- **Input:** Extracted CV + job requirements
- **Returns:** Object with:
  - match_rate (0-1)
  - strengths (array)
  - gaps (array)
  - feedback (string)
  - scores (object)

#### `evaluateProject(projectContent: string, rubric: any): Promise<any>`

- **Temperature:** 0.3
- **Input:** Project text + scoring rubric
- **Returns:** Object with:
  - score (1-5)
  - feedback (string)
  - strengths (array)
  - improvements (array)
  - scores (1-5 for: correctness, codeQuality, resilience, documentation, creativity)

#### `generateFinalSummary(cvEval: any): Promise<any>`

- **Temperature:** 0.4
- **Max Tokens:** 500
- **Input:** CV evaluation object
- **Returns:** Structured summary with recommendations

#### `extractCVToJSON(rawText: string): Promise<any>`

- **Temperature:** 0.1
- **Extracts structured CV data** from raw text

#### `RoleSuggestion(extractedCv: object): Promise<any>`

- **Temperature:** 0.1
- **Suggests suitable roles** based on CV profile

#### `SummaryRecommendation(extractedCv, roleSuggestion, jobListed): Promise<any>`

- **Temperature:** 0.1
- **Generates recommendations** based on CV, roles, and available jobs

#### Helper Methods

##### `parseJSON(text: string, defaultValue: any): any`

- Cleans markdown code blocks
- Attempts JSON parsing
- Returns default value on error

### Dependencies

- OpenAI Service
- Prompts configuration

---

## 9. VECTORDB SERVICE

**File:** `src/services/vectordb/vectordb.service.ts`

### Purpose

Vector database operations for semantic search (Pinecone or in-memory).

### Configuration

- **Supports:** Pinecone cloud + in-memory fallback
- **Embedding Model:** text-embedding-3-small (1536 dimensions)
- **Target Dimensions:** 384 (reduced via averaging)

### Methods

#### `upsertDocuments(documents: VectorDocument[]): Promise<void>`

- **Input:** Array of documents with:
  - id (string)
  - text (content)
  - metadata (object with type: 'job_description' | 'scoring_rubric')
- **Process:**
  1. Generate embeddings for each document
  2. Reduce embeddings from 1536 to 384 dimensions
  3. Normalize vectors
  4. Upload to Pinecone or store in memory

#### `search(query: string, topK?: number, filter?: any): Promise<any[]>`

- **Input:**
  - `query` - Search text
  - `topK` - Number of results (default: 3)
  - `filter` - Metadata filter
- **Output:** Array of matching documents with scores
- **Process:**
  1. Generate embedding for query
  2. Reduce to 384 dimensions
  3. Search Pinecone or in-memory store
  4. Return results sorted by similarity (highest first)
  5. Apply filters if provided

### Helper Methods

#### `cosineSimilarity(a: number[], b: number[]): number`

- Calculates similarity between two embedding vectors (0-1)

#### `matchesFilter(metadata: any, filter: any): boolean`

- Checks if metadata matches filter criteria

#### `reduceDimensions(embedding: number[], targetDim?: number): number[]`

- Reduces embeddings via dimension averaging
- Default target: 384 dimensions
- Includes L2 normalization

### Dependencies

- Pinecone SDK (optional)
- OpenAI Service (for embeddings)

---

## 10. DATA FLOW DIAGRAMS

### CV Evaluation Flow

```
User Upload CV Document
    ↓
DocumentService.saveDocument()
    ↓
QueueService.addEvaluationJob()
    ↓
BullMQ Worker (Evaluation)
    ↓
EvaluationService.processEvaluation()
    ├─ CVEvaluator.evaluate()
    │  ├─ ParserService.parseFile() → Extract text
    │  ├─ LLMChains.extractCVInfo() → Parse CV
    │  ├─ VectorDBService.search() → Get context
    │  ├─ LLMChains.evaluateCV() → Score CV
    │  └─ ScoringService.calculateScore()
    ├─ LLMChains.generateFinalSummary()
    └─ Update Evaluation status "completed"
    ↓
Return Final Result
```

### CV Matcher Flow

```
User Upload CV Document
    ↓
DocumentService.saveDocument()
    ↓
QueueService.addCVMatcher()
    ↓
BullMQ Worker (CV Matcher)
    ↓
EvaluationService.processCvMatcher()
    ├─ ParserService.parseFile()
    ├─ LLMChains.extractCVToJSON()
    ├─ LLMChains.RoleSuggestion()
    ├─ ScrapingService.FindJobs()
    ├─ ScrapingService.matchWithJobs()
    ├─ LLMChains.SummaryRecommendation()
    └─ Update CVMatcher status "completed"
    ↓
Return Matcher Result
```

---

## 11. DATA MODELS USED

### Document

```typescript
{
  filename: string,
  originalName: string,
  mimeType: string,
  path: string,
  size: number,
  code_id: ObjectId,
  type: 'cv' | 'project',
  content: string,
  createdAt: Date,
  updatedAt: Date
}
```

### Evaluation

```typescript
{
  cvDocumentId: ObjectId,
  jobDescriptionId: ObjectId,
  candidateName: string,
  code_id: ObjectId,
  status: 'queued' | 'processing' | 'completed' | 'failed',
  result: Object,
  error: string,
  createdAt: Date,
  updatedAt: Date
}
```

### CVMatcher

```typescript
{
  cvDocumentId: ObjectId,
  code_id: ObjectId,
  status: 'queued' | 'processing' | 'completed' | 'failed',
  result: Object,
  error: string,
  createdAt: Date,
  updatedAt: Date
}
```

### JobDescription

```typescript
{
  title: string,
  requirements: string,
  scoringWeights: Object,
  createdAt: Date,
  updatedAt: Date
}
```

---

## 12. EXTERNAL DEPENDENCIES

### NPM Packages

- **bullmq** - Job queue management
- **redis** - Redis client
- **openai** - OpenAI API SDK
- **pdf-parse** - PDF text extraction
- **mammoth** - DOCX text extraction
- **@pinecone-database/pinecone** - Vector database (optional)
- **mongoose** - MongoDB ODM

### Services/APIs

- **Redis Server** - Queue backend
- **MongoDB** - Data persistence
- **OpenAI API** - LLM completions & embeddings
- **Pinecone API** - Vector search (optional)

---

## 13. ERROR HANDLING

### Retry Strategy

- **Max Retries:** 3 attempts
- **Backoff:** Exponential (5000ms initial)
- **Used in:** OpenAI requests, job processing

### Error Propagation

- Services throw `AppError` with status codes
- Errors logged with context
- Job failures stored in database

### Fallback Mechanisms

- Mock mode when OpenAI API disabled
- In-memory vector search when Pinecone unavailable
- Document parsing failures trigger appropriate error responses

---

## 14. CONFIGURATION REQUIREMENTS

### Environment Variables

- `OPENAI_API_KEY` - OpenAI API key
- `REDIS_URL` - Redis connection string (format: `redis://[user:password]@host:port/db`)
- `PINECONE_API_KEY` - Pinecone API key (optional)
- `PINECONE_INDEX_NAME` - Pinecone index name
- `MONGODB_URI` - MongoDB connection string

### Config Files

- `config.database` - Database configuration
- `config.openai` - OpenAI settings (model, temperature, retries)
- `config.pinecone` - Pinecone settings

---

## 15. KEY IMPLEMENTATION NOTES FOR REWRITE

1. **Service Pattern:** All services are singletons (instantiated once)
2. **Async/Promise-based:** All I/O operations return Promises
3. **Error Handling:** Use try-catch blocks, throw custom errors
4. **Logging:** Log all major operations with context
5. **Job Processing:** Use callback functions for queue workers
6. **Vector Operations:** Always normalize embeddings after reduction
7. **State Management:** Update database status for async operations
8. **Type Safety:** Maintain TypeScript interfaces for data structures
9. **JSON Parsing:** Include fallback defaults for LLM responses
10. **Connection Pooling:** Reuse connections (Redis, Pinecone, MongoDB)

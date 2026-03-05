# Database Schema

## Overview

**PostgreSQL 18** database schema for AI Novel Studio Pro.

---

## ER Diagram

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│    Users    │───────│    Projects │───────│    Chapters │
├─────────────┤       ├─────────────┤       ├─────────────┤
│ id          │       │ id          │       │ id          │
│ username    │       │ user_id     │       │ project_id  │
│ email       │       │ title       │       │ title       │
│ password_hash│      │ description │       │ content     │
│ created_at  │       │ genre       │       │ word_count  │
│ updated_at  │       │ status      │       │ created_at  │
└─────────────┘       │ created_at  │       │ updated_at  │
                      │ updated_at  │       │ ai_gens     │
                      └─────────────┘       └─────────────┘
                                              │
                                              │
                      ┌───────────────────────┴───────────────────────┐
                      │                                               │
                      ↓                                               ↓
              ┌─────────────┐                               ┌─────────────┐
              │  Characters │                               │ Evolution   │
              ├─────────────┤                               ├─────────────┤
              │ id          │                               │ id          │
              │ project_id  │                               │ project_id  │
              │ name        │                               │ gene_id     │
              │ description │                               │ capsule_id  │
              │ traits      │                               │ strategy    │
              │ relationships│                              │ logs        │
              │ created_at  │                               │ created_at  │
              │ updated_at  │                               └─────────────┘
              └─────────────┘
                      │
                      │
                      ↓
              ┌─────────────┐
              │  Comments   │
              ├─────────────┤
              │ id          │
              │ chapter_id  │
              │ user_id     │
              │ position    │
              │ content     │
              │ created_at  │
              │ updated_at  │
              └─────────────┘
```

---

## Tables

### users

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  avatar_url VARCHAR(500),
  email_verified BOOLEAN DEFAULT FALSE,
  theme VARCHAR(20) DEFAULT 'light',
  language VARCHAR(10) DEFAULT 'zh-CN',
  two_factor_enabled BOOLEAN DEFAULT FALSE,
  two_factor_secret VARCHAR(255),
  last_login_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  CONSTRAINT username_length CHECK (char_length(username) >= 3),
  CONSTRAINT email_valid CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
);

-- Indexes
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at DESC);

-- Triggers for updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_users_updated_at
  BEFORE UPDATE ON users
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

---

### projects

```sql
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(100) NOT NULL,
  description TEXT,
  genre VARCHAR(50),
  status VARCHAR(20) DEFAULT 'draft', -- draft, publishing, published
  cover_image_url VARCHAR(500),
  outline TEXT,
  total_words INTEGER DEFAULT 0,
  chapter_count INTEGER DEFAULT 0,
  character_count INTEGER DEFAULT 0,
  ai_generations INTEGER DEFAULT 0,
  token_usage INTEGER DEFAULT 0,
  total_cost DECIMAL(10, 2) DEFAULT 0.00,
  progress INTEGER DEFAULT 0,
  is_public BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  CONSTRAINT title_length CHECK (char_length(title) >= 1 AND char_length(title) <= 100),
  CONSTRAINT status_valid CHECK (status IN ('draft', 'publishing', 'published'))
);

-- Indexes
CREATE INDEX idx_projects_user_id ON projects(user_id);
CREATE INDEX idx_projects_status ON projects(status);
CREATE INDEX idx_projects_created_at ON projects(created_at DESC);
CREATE INDEX idx_projects_genre ON projects(genre);

-- Full-text search
CREATE INDEX idx_projects_search ON projects USING GIN(to_tsvector('simple', title || ' ' || COALESCE(description, '')));

-- Triggers for updated_at
CREATE TRIGGER update_projects_updated_at
  BEFORE UPDATE ON projects
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

---

### chapters

```sql
CREATE TABLE chapters (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  title VARCHAR(100) NOT NULL,
  content TEXT,
  word_count INTEGER DEFAULT 0,
  status VARCHAR(20) DEFAULT 'draft', -- draft, in_progress, completed
  order_index INTEGER,
  outline TEXT,
  ai_generations JSONB DEFAULT '[]',
  quality_score DECIMAL(5, 4) DEFAULT 0.0000,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  CONSTRAINT title_length CHECK (char_length(title) >= 1 AND char_length(title) <= 100),
  CONSTRAINT status_valid CHECK (status IN ('draft', 'in_progress', 'completed')),
  CONSTRAINT word_count_positive CHECK (word_count >= 0)
);

-- Indexes
CREATE INDEX idx_chapters_project_id ON chapters(project_id);
CREATE INDEX idx_chapters_order_index ON chapters(project_id, order_index);
CREATE INDEX idx_chapters_status ON chapters(status);
CREATE INDEX idx_chapters_created_at ON chapters(created_at DESC);
CREATE INDEX idx_chapters_quality_score ON chapters(quality_score DESC);

-- Trigger for word count calculation
CREATE OR REPLACE FUNCTION calculate_word_count()
RETURNS TRIGGER AS $$
BEGIN
  NEW.word_count = length(NEW.content) - length(regexp_replace(NEW.content, '\s', '', 'g'));
  RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER calculate_chapter_word_count
  BEFORE INSERT OR UPDATE ON chapters
  FOR EACH ROW
  EXECUTE FUNCTION calculate_word_count();
```

---

### characters

```sql
CREATE TABLE characters (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  name VARCHAR(50) NOT NULL,
  description TEXT,
  avatar_url VARCHAR(500),
  traits JSONB DEFAULT '{}',
  relationships JSONB DEFAULT '[]',
  dialogue_count INTEGER DEFAULT 0,
  plot_involvement INTEGER DEFAULT 0,
  appearance TEXT,
  personality TEXT,
  background TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  CONSTRAINT name_length CHECK (char_length(name) >= 1 AND char_length(name) <= 50)
);

-- Indexes
CREATE INDEX idx_characters_project_id ON characters(project_id);
CREATE INDEX idx_characters_name ON characters(name);
CREATE INDEX idx_characters_created_at ON characters(created_at DESC);

-- Triggers for updated_at
CREATE TRIGGER update_characters_updated_at
  BEFORE UPDATE ON characters
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

---

### comments

```sql
CREATE TABLE comments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  chapter_id UUID NOT NULL REFERENCES chapters(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id),
  parent_id UUID REFERENCES comments(id) ON DELETE CASCADE,
  position JSONB, -- {line: 10, character: 20}
  content TEXT NOT NULL,
  is_pinned BOOLEAN DEFAULT FALSE,
  is_deleted BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  CONSTRAINT content_length CHECK (char_length(content) >= 1)
);

-- Indexes
CREATE INDEX idx_comments_chapter_id ON comments(chapter_id);
CREATE INDEX idx_comments_user_id ON comments(user_id);
CREATE INDEX idx_comments_parent_id ON comments(parent_id);
CREATE INDEX idx_comments_created_at ON comments(created_at DESC);
CREATE INDEX idx_comments_is_pinned ON comments(is_pinned DESC, created_at DESC);
```

---

### ai_generations

```sql
CREATE TABLE ai_generations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  chapter_id UUID NOT NULL REFERENCES chapters(id) ON DELETE CASCADE,
  project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id),
  type VARCHAR(50) NOT NULL, -- continue, generate, regenerate, polish, translate
  model VARCHAR(50) NOT NULL, -- gpt-4o-mini, gpt-4, claude-3.5-sonnet, gemini-pro
  content TEXT NOT NULL,
  original_content TEXT,
  prompt TEXT,
  tokens_used INTEGER DEFAULT 0,
  cost DECIMAL(10, 4) DEFAULT 0.0000,
  temperature DECIMAL(3, 2) DEFAULT 0.70,
  max_tokens INTEGER DEFAULT 32000,
  quality_score DECIMAL(5, 4) DEFAULT 0.0000,
  rejection_reason TEXT,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),

  CONSTRAINT type_valid CHECK (type IN ('continue', 'generate', 'regenerate', 'polish', 'translate')),
  CONSTRAINT model_valid CHECK (model IN ('gpt-4o-mini', 'gpt-4', 'claude-3.5-sonnet', 'gemini-pro', 'local'))
);

-- Indexes
CREATE INDEX idx_ai_generations_chapter_id ON ai_generations(chapter_id);
CREATE INDEX idx_ai_generations_project_id ON ai_generations(project_id);
CREATE INDEX idx_ai_generations_user_id ON ai_generations(user_id);
CREATE INDEX idx_ai_generations_created_at ON ai_generations(created_at DESC);
CREATE INDEX idx_ai_generations_model ON ai_generations(model);
```

---

### evolution_events

```sql
CREATE TABLE evolution_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  chapter_id UUID REFERENCES chapters(id) ON DELETE SET NULL,
  gene_id VARCHAR(50) NOT NULL,
  capsule_id VARCHAR(50),
  strategy VARCHAR(20) NOT NULL, -- balanced, innovate, harden, repair-only
  status VARCHAR(20) DEFAULT 'pending', -- pending, running, completed, failed
  result JSONB,
  logs TEXT[] DEFAULT '{}',
  error_message TEXT,
  execution_time_ms INTEGER,
  quality_score DECIMAL(5, 4) DEFAULT 0.0000,
  improvement_percentage DECIMAL(5, 2),
  signal_type VARCHAR(50), -- quality, coherence, variety
  created_at TIMESTAMP DEFAULT NOW(),
  completed_at TIMESTAMP,

  CONSTRAINT strategy_valid CHECK (strategy IN ('balanced', 'innovate', 'harden', 'repair-only')),
  CONSTRAINT status_valid CHECK (status IN ('pending', 'running', 'completed', 'failed'))
);

-- Indexes
CREATE INDEX idx_evolution_events_project_id ON evolution_events(project_id);
CREATE INDEX idx_evolution_events_chapter_id ON evolution_events(chapter_id);
CREATE INDEX idx_evolution_events_gene_id ON evolution_events(gene_id);
CREATE INDEX idx_evolution_events_strategy ON evolution_events(strategy);
CREATE INDEX idx_evolution_events_status ON evolution_events(status);
CREATE INDEX idx_evolution_events_created_at ON evolution_events(created_at DESC);
```

---

### cost_logs

```sql
CREATE TABLE cost_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  project_id UUID REFERENCES projects(id),
  chapter_id UUID REFERENCES chapters(id),
  generation_id UUID REFERENCES ai_generations(id),
  model VARCHAR(50) NOT NULL,
  tokens_used INTEGER NOT NULL,
  cost DECIMAL(10, 4) NOT NULL,
  operation VARCHAR(50) NOT NULL, -- generation, regeneration, optimization
  created_at TIMESTAMP DEFAULT NOW(),

  CONSTRAINT model_valid CHECK (model IN ('gpt-4o-mini', 'gpt-4', 'claude-3.5-sonnet', 'gemini-pro'))
);

-- Indexes
CREATE INDEX idx_cost_logs_user_id ON cost_logs(user_id);
CREATE INDEX idx_cost_logs_project_id ON cost_logs(project_id);
CREATE INDEX idx_cost_logs_model ON cost_logs(model);
CREATE INDEX idx_cost_logs_created_at ON cost_logs(created_at DESC);
```

---

### webhooks

```sql
CREATE TABLE webhooks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  url VARCHAR(500) NOT NULL,
  events VARCHAR(50)[] NOT NULL, -- ['chapter_created', 'chapter_updated']
  secret VARCHAR(255) NOT NULL,
  is_active BOOLEAN DEFAULT TRUE,
  last_triggered_at TIMESTAMP,
  failed_attempts INTEGER DEFAULT 0,
  last_error TEXT,
  created_at TIMESTAMP DEFAULT NOW(),

  CONSTRAINT url_valid CHECK (url ~* '^https?://')
);

-- Indexes
CREATE INDEX idx_webhooks_user_id ON webhooks(user_id);
CREATE INDEX idx_webhooks_is_active ON webhooks(is_active);
```

---

### user_settings

```sql
CREATE TABLE user_settings (
  user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  default_model VARCHAR(50) DEFAULT 'gpt-4o-mini',
  default_temperature DECIMAL(3, 2) DEFAULT 0.70,
  default_max_tokens INTEGER DEFAULT 32000,
  daily_budget DECIMAL(10, 2) DEFAULT 50.00,
  monthly_budget DECIMAL(10, 2) DEFAULT 500.00,
  auto_save_interval INTEGER DEFAULT 10,
  theme VARCHAR(20) DEFAULT 'light',
  language VARCHAR(10) DEFAULT 'zh-CN',
  notifications_enabled BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_user_settings_theme ON user_settings(theme);

-- Triggers for updated_at
CREATE TRIGGER update_user_settings_updated_at
  BEFORE UPDATE ON user_settings
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

---

## Relationships

```sql
-- Many-to-One: Chapters → Projects
ALTER TABLE chapters ADD CONSTRAINT chapters_project_id_fkey
  FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;

-- Many-to-One: Characters → Projects
ALTER TABLE characters ADD CONSTRAINT characters_project_id_fkey
  FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;

-- Many-to-One: Comments → Chapters
ALTER TABLE comments ADD CONSTRAINT comments_chapter_id_fkey
  FOREIGN KEY (chapter_id) REFERENCES chapters(id) ON DELETE CASCADE;

-- Many-to-One: AI Generations → Chapters
ALTER TABLE ai_generations ADD CONSTRAINT ai_generations_chapter_id_fkey
  FOREIGN KEY (chapter_id) REFERENCES chapters(id) ON DELETE CASCADE;

-- Many-to-One: AI Generations → Projects
ALTER TABLE ai_generations ADD CONSTRAINT ai_generations_project_id_fkey
  FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;

-- Many-to-One: Evolution Events → Projects
ALTER TABLE evolution_events ADD CONSTRAINT evolution_events_project_id_fkey
  FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;

-- Many-to-One: Evolution Events → Chapters
ALTER TABLE evolution_events ADD CONSTRAINT evolution_events_chapter_id_fkey
  FOREIGN KEY (chapter_id) REFERENCES chapters(id) ON DELETE SET NULL;

-- Many-to-One: Cost Logs → Users
ALTER TABLE cost_logs ADD CONSTRAINT cost_logs_user_id_fkey
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL;

-- Many-to-One: Cost Logs → Projects
ALTER TABLE cost_logs ADD CONSTRAINT cost_logs_project_id_fkey
  FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE SET NULL;

-- Many-to-One: Cost Logs → Chapters
ALTER TABLE cost_logs ADD CONSTRAINT cost_logs_chapter_id_fkey
  FOREIGN KEY (chapter_id) REFERENCES chapters(id) ON DELETE SET NULL;

-- Many-to-One: Cost Logs → AI Generations
ALTER TABLE cost_logs ADD CONSTRAINT cost_logs_generation_id_fkey
  FOREIGN KEY (generation_id) REFERENCES ai_generations(id) ON DELETE SET NULL;

-- Many-to-One: Webhooks → Users
ALTER TABLE webhooks ADD CONSTRAINT webhooks_user_id_fkey
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;

-- Many-to-One: User Settings → Users
ALTER TABLE user_settings ADD CONSTRAINT user_settings_user_id_fkey
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;
```

---

## Views

### Projects with Statistics View

```sql
CREATE VIEW projects_with_stats AS
SELECT
  p.id,
  p.user_id,
  p.title,
  p.description,
  p.genre,
  p.status,
  p.total_words,
  p.chapter_count,
  p.character_count,
  p.progress,
  p.created_at,
  p.updated_at,
  COALESCE(c.chapter_count, 0) as actual_chapters,
  COALESCE(p.progress, 0) as calculated_progress,
  (SELECT COUNT(*) FROM characters c2 WHERE c2.project_id = p.id) as actual_characters,
  (SELECT COUNT(*) FROM ai_generations ag2 WHERE ag2.project_id = p.id) as actual_generations
FROM projects p
LEFT JOIN (
  SELECT project_id, COUNT(*) as chapter_count
  FROM chapters
  GROUP BY project_id
) c ON p.id = c.project_id
WHERE p.is_public = TRUE OR p.user_id = current_setting('app.current_user_id')::UUID;
```

### Chapter Quality Analysis View

```sql
CREATE VIEW chapter_quality_analysis AS
SELECT
  c.id as chapter_id,
  c.title,
  c.word_count,
  c.quality_score,
  p.title as project_title,
  u.username,
  c.created_at,
  CASE
    WHEN c.quality_score >= 0.9 THEN 'excellent'
    WHEN c.quality_score >= 0.8 THEN 'good'
    WHEN c.quality_score >= 0.7 THEN 'average'
    ELSE 'poor'
  END as quality_level
FROM chapters c
JOIN projects p ON c.project_id = p.id
JOIN users u ON p.user_id = u.id
ORDER BY c.quality_score DESC;
```

### User Spending View

```sql
CREATE VIEW user_spending AS
SELECT
  u.id as user_id,
  u.username,
  COALESCE(SUM(cl.cost), 0) as total_cost,
  COALESCE(SUM(cl.tokens_used), 0) as total_tokens,
  COUNT(DISTINCT cl.project_id) as projects_with_ai
FROM users u
LEFT JOIN cost_logs cl ON u.id = cl.user_id
GROUP BY u.id, u.username;
```

---

## Extensions

```sql
-- Enable necessary extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "pg_trgm"; -- for faster text search
CREATE EXTENSION IF NOT EXISTS "pg_stat_statements"; -- for performance monitoring

-- Configure pg_trgm
ALTER TABLE projects SET (toast.target = 1024);
```

---

## Performance Optimizations

### Connection Pooling

```sql
-- Connection pool settings (in postgresql.conf)
max_connections = 200
shared_buffers = 512MB
effective_cache_size = 2GB
maintenance_work_mem = 64MB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 4MB
min_wal_size = 1GB
max_wal_size = 4GB
```

### Connection Pool in Application

```python
# Python example (asyncpg)
import asyncpg

pool = await asyncpg.create_pool(
    database='ai_novel_studio',
    user='mumuai',
    password='password',
    host='localhost',
    port=5432,
    min_size=5,
    max_size=30,
    command_timeout=60
)
```

---

## Backup Strategy

### Automatic Backup

```sql
-- Create backup script
-- backup.sh
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/postgres"
mkdir -p $BACKUP_DIR

pg_dump -U mumuai -d ai_novel_studio -F c -f "$BACKUP_DIR/backup_$DATE.dump"

# Keep only last 7 days
find $BACKUP_DIR -name "backup_*.dump" -mtime +7 -delete

# Upload to S3
aws s3 cp "$BACKUP_DIR/backup_$DATE.dump" s3://your-bucket/postgres/
```

---

**Database Version**: 1.0
**PostgreSQL Version**: 18
**Last Updated**: 2026-03-04

🚀 **数据库设计完成！**
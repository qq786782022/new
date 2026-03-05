# API Documentation

## Base URL

```
http://localhost:8000/api/v1
```

---

## Authentication

### Login

```http
POST /auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "admin123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "token": "jwt_token_here",
    "user": {
      "id": "uuid",
      "username": "admin",
      "email": "admin@example.com"
    }
  }
}
```

### Register

```http
POST /auth/register
Content-Type: application/json

{
  "username": "user1",
  "email": "user1@example.com",
  "password": "password123"
}
```

---

## Projects

### Create Project

```http
POST /projects
Authorization: Bearer {token}

{
  "title": "我的小说",
  "description": "这是一部小说",
  "genre": "奇幻",
  "cover_image": "base64_image"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "project_id",
    "title": "我的小说",
    "description": "这是一部小说",
    "genre": "奇幻",
    "status": "draft",
    "created_at": "2026-03-04T12:00:00Z"
  }
}
```

### Get Projects

```http
GET /projects?page=1&limit=20
Authorization: Bearer {token}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "projects": [
      {
        "id": "project_id",
        "title": "我的小说",
        "description": "这是一部小说",
        "genre": "奇幻",
        "status": "draft",
        "created_at": "2026-03-04T12:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 100,
      "total_pages": 5
    }
  }
}
```

### Get Project Details

```http
GET /projects/:id
Authorization: Bearer {token}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "project_id",
    "title": "我的小说",
    "description": "这是一部小说",
    "genre": "奇幻",
    "status": "draft",
    "characters": [
      {
        "id": "char_id",
        "name": "主角",
        "description": "..."
      }
    ],
    "chapters": [
      {
        "id": "chapter_id",
        "title": "第一章",
        "word_count": 5000
      }
    ],
    "created_at": "2026-03-04T12:00:00Z"
  }
}
```

---

## Chapters

### Create Chapter

```http
POST /projects/:id/chapters
Authorization: Bearer {token}

{
  "title": "第一章 开端",
  "content": "故事开始..."
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "chapter_id",
    "project_id": "project_id",
    "title": "第一章 开端",
    "content": "故事开始...",
    "word_count": 1000,
    "created_at": "2026-03-04T12:00:00Z"
  }
}
```

### Get Chapter

```http
GET /chapters/:id
Authorization: Bearer {token}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "chapter_id",
    "project_id": "project_id",
    "title": "第一章 开端",
    "content": "故事开始...",
    "word_count": 1000,
    "created_at": "2026-03-04T12:00:00Z",
    "updated_at": "2026-03-04T12:00:00Z",
    "ai_generations": [
      {
        "id": "gen_id",
        "type": "continue",
        "content": "继续生成的内容",
        "created_at": "2026-03-04T12:00:00Z"
      }
    ]
  }
}
```

### Update Chapter

```http
PUT /chapters/:id
Authorization: Bearer {token}

{
  "title": "第一章 修改后",
  "content": "修改后的内容..."
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "chapter_id",
    "title": "第一章 修改后",
    "content": "修改后的内容...",
    "word_count": 1100,
    "updated_at": "2026-03-04T12:00:00Z"
  }
}
```

### Delete Chapter

```http
DELETE /chapters/:id
Authorization: Bearer {token}
```

**Response:**
```json
{
  "success": true,
  "message": "Chapter deleted successfully"
}
```

### AI Generation

```http
POST /chapters/:id/ai/generate
Authorization: Bearer {token}

{
  "type": "continue",
  "prompt": "继续写下去",
  "model": "gpt-4o-mini",
  "temperature": 0.7,
  "max_tokens": 2000
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "gen_id",
    "type": "continue",
    "content": "继续生成的内容...",
    "word_count": 1500,
    "model": "gpt-4o-mini",
    "temperature": 0.7,
    "created_at": "2026-03-04T12:00:00Z"
  }
}
```

### Regenerate

```http
POST /chapters/:id/ai/regenerate
Authorization: Bearer {token}

{
  "original_content": "原内容",
  "prompt": "重新生成"
}
```

---

## Characters

### Create Character

```http
POST /projects/:id/characters
Authorization: Bearer {token}

{
  "name": "张三",
  "description": "一个勇敢的战士",
  "traits": {
    "age": 25,
    "gender": "male",
    "personality": "勇敢、正直"
  },
  "relationships": [
    {
      "with": "李四",
      "type": "friend",
      "description": "最好的朋友"
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "char_id",
    "project_id": "project_id",
    "name": "张三",
    "description": "一个勇敢的战士",
    "traits": {
      "age": 25,
      "gender": "male",
      "personality": "勇敢、正直"
    },
    "relationships": [...],
    "created_at": "2026-03-04T12:00:00Z"
  }
}
```

### Get Character

```http
GET /characters/:id
Authorization: Bearer {token}
```

### Update Character

```http
PUT /characters/:id
Authorization: Bearer {token}
```

### Delete Character

```http
DELETE /characters/:id
Authorization: Bearer {token}
```

---

## Collaboration

### Join Room

```http
POST /collaboration/:project_id/join
Authorization: Bearer {token}

{
  "user_id": "user_id",
  "user_name": "张三",
  "color": "#FF0000"
}
```

**WebSocket Event:**
```json
{
  "type": "room_joined",
  "user": {
    "id": "user_id",
    "name": "张三",
    "color": "#FF0000"
  }
}
```

### Cursor Move

**WebSocket Event:**
```json
{
  "type": "cursor_move",
  "user_id": "user_id",
  "user_name": "张三",
  "position": {
    "line": 10,
    "character": 20
  }
}
```

### Content Update

**WebSocket Event:**
```json
{
  "type": "content_update",
  "user_id": "user_id",
  "content": "更新的内容",
  "version": 2
}
```

### Comment Add

**WebSocket Event:**
```json
{
  "type": "comment_add",
  "user_id": "user_id",
  "chapter_id": "chapter_id",
  "position": {
    "line": 15,
    "character": 30
  },
  "content": "这是一个评论"
}
```

---

## AI Evolution (EvoMap)

### Analyze Logs

```http
POST /ai/evolution/analyze
Authorization: Bearer {token}

{
  "project_id": "project_id",
  "chapter_id": "chapter_id"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "signals": [
      {
        "type": "quality",
        "severity": "warning",
        "content": "章节字数不足",
        "suggestion": "建议增加1000字"
      }
    ],
    "genes": [
      {
        "id": "fix-length",
        "name": "修复字数",
        "description": "自动扩展章节内容"
      }
    ],
    "strategy": "balanced"
  }
}
```

### Generate GEP Protocol

```http
POST /ai/evolution/gep
Authorization: Bearer {token}

{
  "project_id": "project_id",
  "signals": ["quality", "coherence"],
  "strategy": "balanced"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "protocol": {
      "version": "1.0.0",
      "strategy": "balanced",
      "genes": [
        {
          "id": "fix-length",
          "name": "修复字数",
          "prompt": "请扩展章节内容..."
        }
      ],
      "capsules": [
        {
          "id": "outline-generator",
          "name": "大纲生成器",
          "prompt": "生成大纲..."
        }
      ]
    },
    "execution_plan": [
      {
        "step": 1,
        "action": "generate_outline",
        "gene": "outline-generator"
      },
      {
        "step": 2,
        "action": "generate_content",
        "gene": "fix-length"
      }
    ]
  }
}
```

### Execute Evolution

```http
POST /ai/evolution/execute
Authorization: Bearer {token}

{
  "project_id": "project_id",
  "protocol": {
    "genes": [...],
    "capsules": [...]
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "result": {
      "chapter_id": "chapter_id",
      "content": "新的内容",
      "changes": [
        {
          "gene": "fix-length",
          "description": "字数扩展1000字",
          "quality_score": 0.85
        }
      ]
    },
    "event": {
      "id": "event_id",
      "project_id": "project_id",
      "gene_id": "fix-length",
      "strategy": "balanced",
      "timestamp": "2026-03-04T12:00:00Z"
    }
  }
}
```

---

## Statistics

### Get Statistics

```http
GET /statistics
Authorization: Bearer {token}

{
  "project_id": "project_id",
  "period": "last_30_days"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "writing": {
      "total_words": 50000,
      "chapters": 20,
      "daily_avg": 1667,
      "streak": 10
    },
    "characters": {
      "total": 15,
      "with_dialogue": 8,
      "with_plot": 12
    },
    "ai_usage": {
      "total_generations": 100,
      "tokens_used": 500000,
      "cost": 50.00,
      "quality_score": 0.85
    },
    "evolution": {
      "total_events": 50,
      "successful": 48,
      "failed": 2,
      "success_rate": 96
    }
  }
}
```

---

## Analysis

### Get Character Analysis

```http
GET /analysis/characters/:project_id
Authorization: Bearer {token}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "characters": [
      {
        "name": "张三",
        "appearance": "25岁，男性，黑色短发",
        "personality": "勇敢、正直、有责任感",
        "dialogue_count": 50,
        "plot_involvement": 80,
        "growth_trajectory": [
          {
            "chapter": 5,
            "trait": "勇敢",
            "score": 0.8
          },
          {
            "chapter": 10,
            "trait": "有责任感",
            "score": 0.9
          }
        ],
        "relationships": [
          {
            "with": "李四",
            "type": "friend",
            "strength": 0.9
          }
        ]
      }
    ]
  }
}
```

### Get Chapter Statistics

```http
GET /analysis/chapters/:project_id
Authorization: Bearer {token}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "chapters": [
      {
        "id": "chapter_id",
        "title": "第一章",
        "word_count": 5000,
        "coherence": 0.85,
        "originality": 0.90,
        "quality_score": 0.88,
        "character_count": 3,
        "plot_points": 5
      }
    ],
    "summary": {
      "average_word_count": 4800,
      "average_quality": 0.87,
      "best_chapter": "第三章",
      "worst_chapter": "第七章"
    }
  }
}
```

---

## Cost Control

### Get Cost Stats

```http
GET /cost/stats
Authorization: Bearer {token}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "current_month": {
      "tokens_used": 1000000,
      "cost": 100.00,
      "budget": 500.00,
      "percentage": 20
    },
    "daily_trend": [
      {
        "date": "2026-03-01",
        "tokens": 100000,
        "cost": 10.00
      },
      {
        "date": "2026-03-02",
        "tokens": 150000,
        "cost": 15.00
      }
    ],
    "model_usage": {
      "gpt-4o-mini": {
        "tokens": 500000,
        "cost": 50.00
      },
      "gpt-4": {
        "tokens": 300000,
        "cost": 75.00
      }
    }
  }
}
```

### Set Budget

```http
POST /cost/budget
Authorization: Bearer {token}

{
  "monthly": 1000,
  "daily": 50
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "monthly_budget": 1000,
    "daily_budget": 50,
    "current_month": {
      "used": 500,
      "remaining": 500
    }
  }
}
```

---

## Webhook

### Get Webhooks

```http
GET /webhooks
Authorization: Bearer {token}
```

### Create Webhook

```http
POST /webhooks
Authorization: Bearer {token}

{
  "url": "https://your-server.com/webhook",
  "events": ["chapter_created", "chapter_updated"],
  "secret": "your_secret_key"
}
```

### Trigger Webhook

**Event: Chapter Created**
```json
{
  "event": "chapter_created",
  "timestamp": "2026-03-04T12:00:00Z",
  "data": {
    "chapter_id": "chapter_id",
    "project_id": "project_id",
    "title": "第一章"
  }
}
```

---

## Error Responses

### 401 Unauthorized
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid token"
  }
}
```

### 404 Not Found
```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Project not found"
  }
}
```

### 429 Too Many Requests
```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT",
    "message": "Too many requests",
    "retry_after": 60
  }
}
```

---

## WebSocket Events

### Client → Server

| Event | Data | Purpose |
|-------|------|---------|
| `join_room` | `room_id`, `user_info` | Join collaboration room |
| `cursor_move` | `position` | Share cursor position |
| `content_update` | `content`, `version` | Share content changes |
| `comment_add` | `comment` | Add a comment |
| `comment_reply` | `reply` | Reply to comment |

### Server → Client

| Event | Data | Purpose |
|-------|------|---------|
| `room_joined` | `users`, `content` | Room joined, initial content |
| `user_joined` | `user` | New user joined |
| `user_left` | `user_id` | User left |
| `cursor_move` | `user`, `position` | Cursor moved by other user |
| `content_update` | `user`, `content`, `version` | Content updated by other user |
| `comment_add` | `comment` | New comment added |
| `comment_reply` | `reply` | Reply to comment |

---

**API版本**: v1
**最后更新**: 2026-03-04
**状态**: 🚀 Active
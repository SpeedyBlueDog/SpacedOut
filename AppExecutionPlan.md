# SpacedOut - Spaced Repetition Language Learning App

## Project Overview
A web application that helps users learn foreign language vocabulary using scientifically-proven spaced repetition algorithms, with audio pronunciation capabilities for both the front (native language) and back (target language) of flashcards.

## Project Goals & Success Criteria
- **Primary Objective:** Create an effective spaced repetition system for language learning
- **Target Users:** Language learners of all levels, educators, self-study enthusiasts
- **Core Value:** Improve vocabulary retention through scientifically-backed spaced repetition
- **Success Metrics:** User retention rates >70%, average study session >15 minutes, vocabulary retention improvement >40%

## Technical Architecture

### Backend (PHP + MySQL)
- **PHP 8.1+** for server-side logic
- **MySQL 8.0+** for data persistence
- **Apache/Nginx** web server
- **RESTful API** architecture for frontend communication

### Frontend (HTML5 + CSS3 + JavaScript)
- **Vanilla JavaScript** (ES6+) for interactivity
- **Responsive CSS** with modern design principles
- **Progressive Web App (PWA)** capabilities
- **Audio API** integration for pronunciation

## Core Features & Database Design

### Database Schema
```sql
-- Users table for authentication and user management
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP NULL,
    is_active BOOLEAN DEFAULT TRUE,
    preferences JSON DEFAULT NULL
);

-- Languages table for supported language pairs
CREATE TABLE languages (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    code VARCHAR(10) UNIQUE NOT NULL, -- ISO 639-1 codes (en, es, fr, de, etc.)
    flag_icon VARCHAR(255),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Decks table for organizing cards by topic/subject
CREATE TABLE decks (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    source_language_id INT NOT NULL,
    target_language_id INT NOT NULL,
    is_public BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (source_language_id) REFERENCES languages(id),
    FOREIGN KEY (target_language_id) REFERENCES languages(id)
);

-- Cards table for individual vocabulary items
CREATE TABLE cards (
    id INT PRIMARY KEY AUTO_INCREMENT,
    deck_id INT NOT NULL,
    front_text VARCHAR(500) NOT NULL, -- Native language text
    back_text VARCHAR(500) NOT NULL,  -- Target language text
    front_audio_url VARCHAR(500),
    back_audio_url VARCHAR(500),
    difficulty_level ENUM('easy', 'medium', 'hard') DEFAULT 'medium',
    tags JSON DEFAULT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (deck_id) REFERENCES decks(id) ON DELETE CASCADE
);

-- Spaced repetition tracking using SuperMemo 2 algorithm
CREATE TABLE card_reviews (
    id INT PRIMARY KEY AUTO_INCREMENT,
    card_id INT NOT NULL,
    user_id INT NOT NULL,
    review_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    next_review_date TIMESTAMP NOT NULL,
    ease_factor DECIMAL(3,2) DEFAULT 2.5,
    interval_days INT DEFAULT 1,
    review_count INT DEFAULT 0,
    success_count INT DEFAULT 0,
    quality_rating INT CHECK (quality_rating >= 0 AND quality_rating <= 5),
    last_quality_rating INT CHECK (last_quality_rating >= 0 AND last_quality_rating <= 5),
    FOREIGN KEY (card_id) REFERENCES cards(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    UNIQUE KEY unique_user_card (user_id, card_id)
);

-- Audio files storage with metadata
CREATE TABLE audio_files (
    id INT PRIMARY KEY AUTO_INCREMENT,
    card_id INT NOT NULL,
    language_code VARCHAR(10) NOT NULL,
    audio_url VARCHAR(500) NOT NULL,
    file_size INT,
    duration_seconds DECIMAL(5,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (card_id) REFERENCES cards(id) ON DELETE CASCADE
);

-- Indexes for performance optimization
CREATE INDEX idx_cards_deck_id ON cards(deck_id);
CREATE INDEX idx_card_reviews_user_next ON card_reviews(user_id, next_review_date);
CREATE INDEX idx_card_reviews_card_user ON card_reviews(card_id, user_id);
CREATE INDEX idx_decks_user_languages ON decks(user_id, source_language_id, target_language_id);
```

### Spaced Repetition Algorithm (SuperMemo 2 Implementation)
The SuperMemo 2 algorithm is a scientifically-proven spaced repetition system that optimizes learning intervals based on user performance.

#### Algorithm Core Components:
- **Ease Factor (EF):** Starts at 2.5, ranges from 1.3 to 2.5
- **Interval (I):** Days until next review, calculated as I = I × EF
- **Quality Rating:** User's self-assessment (0-5 scale) of how well they knew the answer

#### Implementation Details:
```php
class SuperMemo2 {
    private const MIN_EASE_FACTOR = 1.3;
    private const INITIAL_EASE_FACTOR = 2.5;
    
    public function calculateNextReview(CardReview $review, int $qualityRating): CardReview {
        // Quality rating: 0=complete blackout, 5=perfect response
        if ($qualityRating < 3) {
            // Failed - reset interval and decrease ease factor
            $review->interval_days = 1;
            $review->ease_factor = max(self::MIN_EASE_FACTOR, 
                $review->ease_factor - 0.2);
        } else {
            // Success - increase interval and ease factor
            if ($review->review_count == 0) {
                $review->interval_days = 1;
            } elseif ($review->review_count == 1) {
                $review->interval_days = 6;
            } else {
                $review->interval_days = round($review->interval_days * $review->ease_factor);
            }
            
            $review->ease_factor = max(self::MIN_EASE_FACTOR, 
                $review->ease_factor + (0.1 - (5 - $qualityRating) * (0.08 + (5 - $qualityRating) * 0.02)));
        }
        
        $review->next_review_date = date('Y-m-d H:i:s', 
            strtotime("+{$review->interval_days} days"));
        $review->review_count++;
        $review->success_count += ($qualityRating >= 3 ? 1 : 0);
        $review->last_quality_rating = $qualityRating;
        
        return $review;
    }
}
```

#### Quality Rating Scale:
- **5 (Perfect):** Correct response with no hesitation
- **4 (Correct with hesitation):** Correct response after thinking
- **3 (Correct with difficulty):** Correct response with effort
- **2 (Incorrect but remembered):** Wrong answer but recognized the correct one
- **1 (Incorrect with some recollection):** Wrong answer but had some idea
- **0 (Complete blackout):** No recollection at all

## Key Components & Implementation Plan

### Phase 1: Foundation (Week 1-2)
1. **Project Setup**
   - Initialize Git repository with proper .gitignore
   - Set up development environment (XAMPP/MAMP) with PHP 8.1+
   - Create project structure and configuration files
   - Set up Composer for PHP dependencies

2. **Database Design & Setup**
   - Create MySQL database schema with proper indexes
   - Set up connection handling with PDO and connection pooling
   - Implement basic CRUD operations with prepared statements
   - Create database migration scripts

3. **Backend API Structure**
   - User authentication system with JWT tokens
   - Basic card management endpoints (CRUD operations)
   - Database connection layer with error handling
   - Input validation and sanitization middleware

### Phase 2: Core Functionality (Week 3-4)
1. **Flashcard Management**
   - Create, edit, delete cards with validation
   - Deck organization system with categories and tags
   - Card import/export functionality (CSV, JSON formats)
   - Bulk operations for multiple cards

2. **Spaced Repetition Engine**
   - SuperMemo 2 algorithm implementation
   - Review scheduling logic with daily review queues
   - Performance tracking and analytics
   - Difficulty adjustment based on user responses

3. **Frontend Interface**
   - Card creation form with real-time validation
   - Deck management interface with drag-and-drop
   - Basic review interface with card flipping
   - Progress indicators and statistics

### Phase 3: Audio Integration (Week 5-6)
1. **Text-to-Speech API Integration**
   - **Google Cloud Text-to-Speech** (recommended for quality and language support)
   - **Amazon Polly** (cost-effective alternative)
   - **Microsoft Azure Speech** (enterprise-grade option)
   - Language detection and voice selection with fallback options
   - Audio file generation and storage with compression

2. **Audio Management**
   - Audio file storage system with CDN integration
   - Playback controls with volume and speed adjustment
   - Offline audio caching for PWA functionality
   - Audio quality settings and format options

### Phase 4: Review System & Polish (Week 7-8)
1. **Review Interface**
   - Card flipping animations with CSS transitions
   - Difficulty rating system (0-5 scale) with quick buttons
   - Progress tracking with visual indicators
   - Keyboard shortcuts for efficient reviewing

2. **User Experience Enhancements**
   - Responsive design optimization for all devices
   - Performance improvements with lazy loading
   - Error handling and validation with user-friendly messages
   - Accessibility improvements (ARIA labels, keyboard navigation)

## Technical Implementation Details

### Audio Pronunciation System
- **API Options:**
  - **Google Cloud TTS** (high quality, multiple languages, cost: $4.00 per 1M characters)
  - **Amazon Polly** (good quality, cost-effective, cost: $4.00 per 1M characters)
  - **Microsoft Azure Speech** (excellent quality, comprehensive language support, cost: $16.00 per 1M characters)
- **Audio Storage:** Local file system with CDN integration for performance
- **Language Detection:** Automatic detection using Google Cloud Translation API or manual selection
- **Audio Formats:** MP3 for web, WAV for high quality, OGG for compression
- **Voice Selection:** Natural-sounding voices with gender and accent options

### Spaced Repetition Algorithm
```php
// Pseudo-code for SuperMemo 2 algorithm
function calculateNextReview($card, $quality) {
    if ($quality >= 3) {
        $card->ease_factor = max(1.3, $card->ease_factor + 0.1);
        $card->interval = $card->interval * $card->ease_factor;
    } else {
        $card->ease_factor = max(1.3, $card->ease_factor - 0.2);
        $card->interval = 1; // Reset to daily review
    }
    return $card;
}
```

### Security Considerations
- **Password hashing** with bcrypt (cost factor 12) and salt
- **SQL injection prevention** with prepared statements and PDO
- **XSS protection** with input sanitization and output encoding
- **CSRF protection** for forms with token validation
- **Session management** security with secure cookies and session regeneration
- **Rate limiting** for API endpoints to prevent abuse
- **Input validation** with whitelist approach and length restrictions
- **HTTPS enforcement** for all communications
- **Content Security Policy (CSP)** headers implementation

## User Experience Features

### Learning Flow
1. **Card Creation:** Simple form with text input, audio preview, and language selection
2. **Deck Organization:** Categorize cards by topic, difficulty, or custom tags with search functionality
3. **Review Sessions:** Focused study periods with spaced repetition timing and daily goals
4. **Progress Tracking:** Visual progress bars, statistics, learning streaks, and retention rates
5. **Offline Support:** PWA capabilities for mobile learning with service worker caching
6. **Study Reminders:** Email/push notifications for scheduled reviews
7. **Performance Analytics:** Detailed insights into learning patterns and weak areas

### Interface Design
- **Clean, minimalist design** focusing on content with card-based layout
- **Dark/light mode** toggle for different learning environments and user preference
- **Responsive layout** for desktop, tablet, and mobile with mobile-first approach
- **Accessibility features** for inclusive design (WCAG 2.1 AA compliance)
- **Customizable themes** with color scheme options
- **Keyboard navigation** support for power users
- **Touch-friendly controls** for mobile devices
- **Loading states** and smooth transitions for better UX

## Development Workflow

### Version Control Strategy
- **Main branch** for stable releases
- **Feature branches** for new functionality
- **Development branch** for integration testing

### Testing Approach
- **Unit testing** for PHP backend functions using PHPUnit
- **Integration testing** for API endpoints with automated test suites
- **Frontend testing** with Jest and Testing Library for JavaScript
- **User acceptance testing** for learning flow validation
- **Performance testing** with Lighthouse CI for PWA metrics
- **Security testing** with OWASP ZAP for vulnerability scanning
- **Cross-browser testing** for compatibility validation
- **Mobile testing** on various devices and screen sizes

## Deployment & Hosting

### Development Environment
- **Local development** with XAMPP/MAMP (PHP 8.1+, MySQL 8.0+, Apache 2.4+)
- **Version control** with Git and GitHub/GitLab for collaboration
- **Code editor** with PHP and JavaScript support (VS Code recommended)
- **Composer** for PHP dependency management
- **Node.js** for frontend build tools and testing
- **Docker** for consistent development environments (optional)
- **Postman/Insomnia** for API testing and documentation

### Production Considerations
- **Shared hosting** or **VPS** for cost-effectiveness (DigitalOcean, Linode, AWS EC2)
- **SSL certificate** for secure connections (Let's Encrypt for free SSL)
- **CDN integration** for audio file delivery (Cloudflare, AWS CloudFront)
- **Database backup** strategies with automated daily backups
- **Monitoring and logging** with tools like New Relic or DataDog
- **Load balancing** for high-traffic scenarios
- **Auto-scaling** capabilities for variable load
- **Disaster recovery** plan with geographic redundancy

## Future Enhancements

### Advanced Features
- **Social learning** with shared decks
- **Gamification** elements (badges, leaderboards)
- **Machine learning** for personalized difficulty adjustment
- **Multi-language support** for the interface itself
- **Mobile app** development (React Native/Flutter)

### Analytics & Insights
- **Learning analytics** dashboard
- **Performance metrics** tracking
- **Study pattern analysis**
- **Retention rate** calculations

## Getting Started

### Project Structure
```
SpacedOut/
├── config/
│   ├── database.php
│   ├── app.php
│   └── .env
├── public/
│   ├── index.php
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── audio/
│   └── .htaccess
├── src/
│   ├── Controllers/
│   ├── Models/
│   ├── Services/
│   └── Utils/
├── database/
│   ├── migrations/
│   └── seeds/
├── tests/
├── vendor/
├── composer.json
├── package.json
└── README.md
```

### Recommended First Steps
1. **Project structure setup** and configuration files
   - Create directory structure for MVC architecture
   - Set up Composer with autoloading
   - Configure environment variables and database connections
   - Set up Git repository with proper .gitignore

2. **Database schema creation** and basic PHP connection
   - Execute the complete SQL schema provided above
   - Create database connection class with PDO
   - Implement basic error handling and logging
   - Test connection with sample queries

3. **Simple card creation interface** to test the foundation
   - Create basic HTML form for card input
   - Implement PHP backend for card storage
   - Add basic validation and error handling
   - Test end-to-end card creation flow

This approach will give us a working foundation quickly while building toward the full spaced repetition system.

### Key Implementation Files to Create

#### 1. Database Connection Class
```php
// src/Utils/Database.php
class Database {
    private static $instance = null;
    private $pdo;
    
    private function __construct() {
        $host = $_ENV['DB_HOST'] ?? 'localhost';
        $dbname = $_ENV['DB_NAME'] ?? 'spacedout';
        $username = $_ENV['DB_USERNAME'] ?? 'root';
        $password = $_ENV['DB_PASSWORD'] ?? '';
        
        $this->pdo = new PDO(
            "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
            $username,
            $password,
            [
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES => false
            ]
        );
    }
    
    public static function getInstance(): Database {
        if (self::$instance === null) {
            self::$instance = new self();
        }
        return self::$instance;
    }
    
    public function getConnection(): PDO {
        return $this->pdo;
    }
}
```

#### 2. Card Model
```php
// src/Models/Card.php
class Card {
    private $db;
    
    public function __construct() {
        $this->db = Database::getInstance()->getConnection();
    }
    
    public function create(array $data): int {
        $sql = "INSERT INTO cards (deck_id, front_text, back_text, difficulty_level) 
                VALUES (:deck_id, :front_text, :back_text, :difficulty_level)";
        
        $stmt = $this->db->prepare($sql);
        $stmt->execute([
            'deck_id' => $data['deck_id'],
            'front_text' => $data['front_text'],
            'back_text' => $data['back_text'],
            'difficulty_level' => $data['difficulty_level'] ?? 'medium'
        ]);
        
        return $this->db->lastInsertId();
    }
    
    public function getByDeckId(int $deckId): array {
        $sql = "SELECT * FROM cards WHERE deck_id = :deck_id ORDER BY created_at DESC";
        $stmt = $this->db->prepare($sql);
        $stmt->execute(['deck_id' => $deckId]);
        return $stmt->fetchAll();
    }
}
```

#### 3. Basic Frontend Structure
```html
<!-- public/index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SpacedOut - Language Learning</title>
    <link rel="stylesheet" href="assets/css/style.css">
</head>
<body>
    <div id="app">
        <header>
            <h1>SpacedOut</h1>
            <nav>
                <button id="createCard">Create Card</button>
                <button id="reviewCards">Review Cards</button>
            </nav>
        </header>
        
        <main id="mainContent">
            <!-- Dynamic content will be loaded here -->
        </main>
    </div>
    
    <script src="assets/js/app.js"></script>
</body>
</html>
```

### Technology Stack Summary
- **Backend:** PHP 8.1+, MySQL 8.0+, Apache 2.4+/Nginx 1.18+
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+), Service Workers for PWA
- **Audio:** Text-to-Speech API (Google Cloud TTS/Amazon Polly), Web Audio API
- **Database:** MySQL with optimized schema for spaced repetition, Redis for caching (optional)
- **Security:** bcrypt, prepared statements, CSRF protection, JWT tokens, HTTPS
- **Deployment:** Local development with XAMPP/MAMP, production-ready hosting with CI/CD
- **Testing:** PHPUnit, Jest, Lighthouse CI, OWASP ZAP
- **Development Tools:** Composer, Git, VS Code, Postman, Docker (optional)

### API Endpoints Structure
```php
// RESTful API endpoints for the application
// Base URL: /api/v1

// Authentication
POST   /auth/login          // User login
POST   /auth/register       // User registration
POST   /auth/logout         // User logout
POST   /auth/refresh        // Refresh JWT token

// Users
GET    /users/profile       // Get user profile
PUT    /users/profile       // Update user profile
GET    /users/stats         // Get user learning statistics

// Decks
GET    /decks               // List user's decks
POST   /decks               // Create new deck
GET    /decks/{id}          // Get deck details
PUT    /decks/{id}          // Update deck
DELETE /decks/{id}          // Delete deck
GET    /decks/{id}/cards    // Get cards in deck

// Cards
GET    /cards               // List cards (with filters)
POST   /cards               // Create new card
GET    /cards/{id}          // Get card details
PUT    /cards/{id}          // Update card
DELETE /cards/{id}          // Delete card
POST   /cards/{id}/audio    // Generate audio for card

// Reviews
GET    /reviews/due         // Get cards due for review
POST   /reviews             // Submit review result
GET    /reviews/history     // Get review history
GET    /reviews/stats       // Get review statistics

// Audio
POST   /audio/generate      // Generate TTS audio
GET    /audio/{id}          // Get audio file
DELETE /audio/{id}          // Delete audio file
```

### Error Handling & Response Format
```php
// Standard API response format
class ApiResponse {
    public static function success($data = null, $message = 'Success', $code = 200) {
        http_response_code($code);
        return json_encode([
            'success' => true,
            'message' => $message,
            'data' => $data,
            'timestamp' => date('c'),
            'code' => $code
        ]);
    }
    
    public static function error($message = 'Error', $code = 400, $errors = null) {
        http_response_code($code);
        return json_encode([
            'success' => false,
            'message' => $message,
            'errors' => $errors,
            'timestamp' => date('c'),
            'code' => $code
        ]);
    }
}

// Usage examples:
// return ApiResponse::success($cards, 'Cards retrieved successfully');
// return ApiResponse::error('Invalid input data', 422, $validationErrors);
```

### Success Metrics
- **User engagement:** Daily active users, study session duration, cards reviewed per session
- **Learning effectiveness:** Retention rates, review accuracy, spaced repetition algorithm efficiency
- **Technical performance:** Page load times <3s, API response times <500ms, PWA Lighthouse score >90
- **User satisfaction:** Interface usability, feature adoption, user retention >70% after 30 days
- **Business metrics:** User growth rate, feature usage statistics, performance analytics
- **Quality metrics:** Bug reports, user feedback scores, accessibility compliance

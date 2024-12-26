# Architecture

Details the structure and components of the Step Bet app, both frontend and backend.

## Architecture Diagram

![Step Bet Architecture](https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/Step_Bet_Flowchart.png)

## Frontend Architecture

### Core Components

#### Flutter/FlutterFlow Implementation
* 13 main screens handling different user interactions
* Local state management for token handling
* Page state management for game interactions
* WebView integration for web-based games

### Screen Architecture

#### Authentication Screens
* Sign Up/Sign In page
* Profile creation page
* Account management page

#### Activity Tracking
* Manual step entry interface
* Token conversion system
* Real-time balance updates

#### Game Interfaces
* WebView containers for Blackjack and Plinko
* Native implementation for Mines game
* Token management integration

#### Social & Progress Screens
* Leaderboard display
* Community challenge interface
* Personal vault interface
* User feedback system

## Backend Architecture

### Firebase Services

#### Authentication Service
* User registration and login
* Session management
* Profile data handling

#### Firestore Database
* User data storage
* Game state persistence
* Leaderboard data management
* Challenge tracking

#### Cloud Functions
* Token transaction processing
* Game state validation
* CORS-enabled endpoints
* Security rule enforcement

### Game Integration Architecture

#### Web-Based Games (Blackjack & Plinko)
* Hosted on Netlify/GitHub Pages
* Communication via CORS-enabled endpoints
* JSON response handling
* Secure token management

#### Native Game (Mines)
* Direct FlutterFlow implementation
* Custom actions for game logic
* Integrated state management
* Direct database interactions

### Data Flow

#### Token Management
* Step data input
* Conversion processing (2:1 ratio)
* Balance updates
* Transaction validation

#### Game State Management
* Betting amount verification
* Game state persistence
* Result validation
* Balance synchronization

#### Social Features
* Leaderboard updates
* Challenge progress tracking
* Vault value calculations
* Rank determination

[Back to Top](#architecture)
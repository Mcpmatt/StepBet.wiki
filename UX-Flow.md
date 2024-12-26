# UX Flow

Details the navigation and interaction patterns within Step Bet, showing the NavBar as the primary navigation method for main pages and the interconnection between frontend components and backend services.

## Sign In/Sign Up Page

### Sign In

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/Login_StepBet.png?raw=true" width="300">

### Sign Up

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/SignUp_StepBet.png?raw=true" width="300">

## Navigation Structure

### Primary Navigation (NavBar)

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/navBar_StepBet.png?raw=true">

* Account
* Home (Casino Games)
* Leaderboard
* Vault
* Challenges

## Account Page

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/myAccount_StepBet.png?raw=true" width="300">

### Account Page Navigation

* ### Account Options Page

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/AccountOptions_StepBet.png?raw=true" width="300">

* ### Profile Page

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/Profile_StepBet.png?raw=true" width="300">

* ### Manual Step Entry Page

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/StepEntry_StepBet.png?raw=true" width="300">

## Home Page (Casino Games)

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/HomePage_StepBet.png?raw=true" width="300">

### Home Page Navigation

* ### Blackjack
<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/Blackjack_StepBet.png?raw=true" width="300">

* ### Plinko
<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/Plinko_StepBet.png?raw=true" width="300">

* ### Mines
<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/Mines_StepBet.png?raw=true" width="300">

## Leaderboard Page

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/Leaderboard_StepBet.png?raw=true" width="300">

## Community Challenge Page

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/CommunityChallenge_StepBet.png?raw=true" width="300">

## Vault Page

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/TreasureVault_StepBet.png?raw=true" width="300">

### Session Flow
* Start → Sign Up/Sign In → Account
* Account → Home → Casino Game
* Account → Leaderboard → Vault → Community Challenge
* Home → User Feedback → End

## Component Integration

### Frontend Components
* **Authentication Flow**
    * Start → Sign Up/Sign In
    * Account access
    * Profile management

* **Activity Tracking**
    * Account → Step Entry
    * Token conversion system

* **Game Access**
    * Home (central hub)
    * Game interfaces:
        * Blackjack (web-hosted)
        * Plinko (web-hosted)
        * Mines (native)

### Backend Integration

#### Data Flow Paths
* **Authentication**
    * Firebase Authentication
    * Firebase Storage

* **Game Transactions**
    * Blackjack Cash Out function
    * Plinko Cash Out function
    * Vault Deposit function

* **Data Management**
    * Firestore Database interactions
    * User field updates
    * JSON data object exchanges

#### Hosting Services
* **GitHub Pages**
    * Web-based games
    * URL parameter handling
    * JSON data processing

* **Netlify**
    * Game hosting
    * State management
    * User interaction processing

## Screen Flow Diagram
<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/pageFlow_StepBet(1).png" width="1200">

## Wireframe

<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/wireFrame1_StepBet.png?raw=true" width="1200">
<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/wireFrame2_StepBet.png?raw=true" width="1200">
<img src="https://github.com/Jpiccoli1691/305FitnessCasino/blob/main/img/wireFrame3_StepBet.png?raw=true" width="1200" height="500">

[Back to Top](#ux-flow)
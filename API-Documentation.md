# Backend Services

## Cloud Functions Documentation

Details the Firebase Cloud Functions used in Step Bet for managing game transactions, token balances, and vault updates.

## **handleCashOutPlinko Function**
**Purpose**: Processes token cashout from Plinko game and updates user statistics

**Request Format**:
```javascript
{
    "uid": "string",         // User ID
    "finalBalance": number,  // Final token balance
    "betsPlaced": number,   // Number of bets made
    "totalBetAmount": number // Total amount bet
}
```

#### Operation:

* Updates user's token count
* Marks Plinko cashout status
* Updates betting statistics
* Implements CORS for web game integration

```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
const cors = require('cors')({origin: true});

exports.handleCashOutPlinko = functions.https.onRequest(async (req, res) => {
    // Wrap the entire function in cors handler
    return cors(req, res, async () => {
        try {
            if (req.method === 'GET') {
                res.status(200).json({ message: 'Plinko cashout endpoint is working. Please use POST method.' });
                return;
            }

            const { uid, finalBalance, betsPlaced, totalBetAmount } = req.body;
             
            /* Add detailed logging
               Check FireBase Console logs for values
            console.log('Plinko Cashout Request Values:', {
                uid: uid,
                finalBalance: finalBalance,
                betsPlaced: betsPlaced,
                totalBetAmount: totalBetAmount,
                valueTypes: {
                    finalBalance: typeof finalBalance,
                    betsPlaced: typeof betsPlaced,
                    totalBetAmount: typeof totalBetAmount
                }
            });*/
            
            if (!uid || finalBalance === undefined) {
                throw new Error('Missing required parameters');
            }

            await admin.firestore().collection('users').doc(uid).update({
                token_count: admin.firestore.FieldValue.increment(finalBalance),
                has_cashed_out_plinko: true,
                bets_placed: admin.firestore.FieldValue.increment(betsPlaced),
                total_bet_amount: admin.firestore.FieldValue.increment(totalBetAmount)
            });

            res.status(200).json({ success: true });
            
        } catch (error) {
            console.error('Plinko cashout error:', error);
            res.status(500).json({ error: 'Failed to process Plinko cashout' });
        }
    });
});
```

#### Error Handling:

* Validates required parameters
* Returns 500 status on processing failure

## **handleCashout (Blackjack) Function**
Purpose: Processes token cashout from Blackjack game and updates user statistics
Request Format:
```javascript
{
    "uid": "string",         // User ID
    "finalBalance": number,  // Final token balance
    "betsPlaced": number,   // Number of bets made
    "totalBetAmount": number // Total amount bet
}
```

### Operation:

* Updates user's token count
* Marks Blackjack cashout status
* Updates betting statistics
* Implements CORS for web game integration

```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
const cors = require('cors')({origin: true});


exports.handleCashout = functions.https.onRequest(async (req, res) => {
    // Wrap the entire function in cors handler
    return cors(req, res, async () => {
        try {
            if (req.method === 'GET') {
                res.status(200).json({ message: 'Cashout endpoint is working. Please use POST method.' });
                return;
            }

            const { uid, finalBalance, betsPlaced, totalBetAmount } = req.body;
            
            if (!uid || finalBalance === undefined) {
                throw new Error('Missing required parameters');
            }

            await admin.firestore().collection('users').doc(uid).update({
                token_count: admin.firestore.FieldValue.increment(finalBalance),
                has_cashed_out: true,
                bets_placed: admin.firestore.FieldValue.increment(betsPlaced),
                total_bet_amount: admin.firestore.FieldValue.increment(totalBetAmount)
            });

            res.status(200).json({ success: true });
            
        } catch (error) {
            console.error('Cashout error:', error);
            res.status(500).json({ error: 'Failed to process cashout' });
        }
    });
});
```

#### Error Handling:

* Validates required parameters
* Returns 500 status on processing failure

## **updateUserVault Function**
Purpose: Updates user's vault value and token balance
Request Format:

```javascript 
{
    "uid": "string",         // User ID
    "finalBalance": number,  // Updated token balance
    "vaultValue": number    // New vault value
}
```

#### Operation:

* Updates user's token balance
* Updates vault value
* Implements CORS for web integration
* Includes detailed logging

```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
const cors = require('cors')({origin: true});
// To avoid deployment errors, do not call admin.initializeApp() in your code

exports.updateUserVault = functions.https.onRequest(async (req, res) => {
    return cors(req, res, async () => {
        try {
            if (req.method === 'GET') {
                res.status(200).json({ message: 'Vault update endpoint is working. Please use POST method.' });
                return;
            }

            const { uid, finalBalance, vaultValue } = req.body;
            console.log('Received parameters:', { uid, finalBalance, vaultValue });

            if (!uid || finalBalance === undefined || vaultValue === undefined) {
                console.error('Missing required parameters');
                throw new Error('Missing required parameters');
            }

            const userRef = admin.firestore().collection('users').doc(uid);
            console.log('Updating user document:', userRef.path);

            await userRef.update({
                token_count: finalBalance,
                vault_value: vaultValue
            });

            console.log('User document updated successfully');
            res.status(200).json({ success: true });

        } catch (error) {
            console.error('Vault update error:', error);
            res.status(500).json({ error: 'Failed to update vault' });
        }
    });
});
```

#### Error Handling:

* Validates required parameters
* Logs detailed error information
* Returns 500 status on processing failure

### Common Features
#### Security

* All functions implement CORS protection
* Required parameter validation
* Firebase Authentication integration

### Response Format
```javascript 
// Success
{
    "success": true
}

// Error
{
    "error": "error message"
}
```
Error Codes

200: Success
500: Processing Error

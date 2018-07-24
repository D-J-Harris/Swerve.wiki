# Swerve
Swerve is a P2P payment processing application, that requires no communication of personal information during a transaction. This is done using device accelerometer function in order to pair devices undergoing the same motion. 
​
## Audience
Members of a party looking to reimburse a central payer. Typically used for small transactions such as lift sharing, food and activity payments, the service looks to offer a versatile and unique alternative to the likes of Venmo and Circle.
​
## Experience
A user opens the app... once login flow has completed, the display is dominated by two buttons: 'sender' and 'receiver'. Pressing on either will take the user through to a 'motion pending' screen, with the sender required to input amount to transfer. A sender and receiver will then, in person, clasp phones together and move in a smooth, pseudo-random motion for a few seconds. This will allow for pairing in the backend. A confirmation alert is displayed, and once entered, the transaction completed.
​
# Technical
## Models
A user model will be required for each user, with many input fields being optional (due to anonymity of the app's functionality). Name and UID come bundled and are key to identification/confirmation between parties.
​
## Views/Controllers
- Login flow
- Dashboard, with 'sender' and 'receiver' buttons plus any settings
- Motion pending controller
- Confirmation alert controller
- Additional functionality considered could be added alongside dashboard in a tab bar view

​
## Other
Helper will be needed to generate key from motion, most likely an Obj-C wrapped function written up in MATLAB and converted to C code.
Service layer for login flow.

​
# Weekly Milestone
## Week 4 - Device Pairing Operational
- User impacted accelerometer data working as hoped
- Data captured and graphed, ensure an overlap of clasped device motion looks similar
- Clean data potentially using pass filters, normalisation, quantisation
- Implement high frequency synchronisation feature sent from 'sender'
- Check graphs are now overlapped before manual adaption
- Create/implement algorithm in MATLAB to synthesise data and generate key for pairing
​
## Week 5 - P2P payment processing API
- Decide on best API to implement that will achieve goal, no fees, safe API history
- Create Firebase login flow
- Simple framework for app from above controller considerations
- Implement API between two devices (the key paired ones in final build)

​
## Week 6 - Polish
- Polish design, colours, views
- Consider additional functionality
- Improve pairing algorithm, run tests to get stats on success rate of algorithm etc.
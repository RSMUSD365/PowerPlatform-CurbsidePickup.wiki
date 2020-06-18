##### Table Of Contents  
[Objective](#objective) 

[Scenario](#scenario) 

[Technology](#technology)

[Scenarios](#scenarios)

  1. [Customer Pickup Tablet Application](#customer-pickup-tablet-application)

  2. [Pack order](#pack-order)

  3. [Customer email](#customer-email)

  4. [Deliver order after customer arrives](#deliver-order-after-customer-arrives)

  5. [Cannot locate customer after customer arrives](#cannot-locate-customer-after-customer-arrives)

  6. [Customer arrives but has not checked in with Virtual Agent](#customer-arrives-but-has-not-checked-in-with-virtual-agent)

## Objective
* To provide retail employees an easy and efficient way to manage orders, interface with customers, hand-off orders, and communicate cross-functionally
* Use Power BI to enable businesses to allocate and staff employees effectively and capture customer feedback 

## Scenario
* Christian, a customer at Retailer X, places an order on Retailer X’s website.
* Christian is sent an email stating that his order is received including his order number. He will also be notified of his estimated pickup time.
* Mary, a store employee at Retailer X, pulls up Christian’s order and estimated pickup time on the Curbside Power App on her tablet, packing it before he arrives.
* Christian now receives an email stating that his order is ready for pickup, including his order number, customer name, and a link to a chat.
* By clicking the link in the email when he arrives, Christian is able to open the chat and communicate with Retail X, indicating his location spot and pick-up preferences. 
* Finally, Mary views the delivery instructions in the app, fulfills Christian’s order, and marks it as delivered through the Power App. 
* Christian then receives a thank-you email and can provide feedback here.
* The store manager, Laura, looks at the Power BI dashboard embedded in the app to see real time information on average fulfillment times, orders, arrivals, and customer feedback to make staffing and resource allocation decisions.

## Technology
![This is an image of the technology featured in the Power Platform Curbside Pickup App.](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/Power%20Platform%20Curbside%20Pickup%20Technology.png)

## Scenarios
## Customer Pickup Tablet Application
### Pack order
1. Open up the Teams Power App 
   * Navigation path: Open Microsoft Teams > Teams icon > Curbside Pickup team > Curbside Pickup App tab


2. View the default “Received orders” and click the Refresh icon

3. Select order in the “Received orders” and click the “Pack order” button

4. Confirm that the order has a pickup time, order number, and item(s)

5. Select the checkbox by each item once it has been picked or select “Select all” checkbox, then click the “Confirm” button

6. View the order that has been packed
   * Navigation path: “Packed orders” in drop-down


### Customer email
1. Open up Outlook and view the most recently received email
   * Confirm that the email has a customer name, pickup time, and order number
   * Note that a link to Microsoft Virtual Agent is included


2. Click the Virtual Agent link to open a chat

3. Follow the prompts and type in “I am here”

4. VA will ask your phone number: Find the phone number that is associated with the order that was just inputted
   * It will display the order number that is associated with that phone number


5. Confirm in the email that the order number matches
   * Answer with “Yes” if the order number is correct
   * Answer with “No” if the order number is incorrect
   1 VA will then prompt you for the correct order number. Simply copy and paste the order number from the email


6. VA will prompt for the color and make of the car after the order number is confirmed

7. Enter any color and make of a car

8. When it prompts for a spot number, enter a single integer

9. Virtual Agent will then prompt if you would like to have the order handed off, or if it would be better to be placed in the trunk

10. Click the button for “Place in Trunk” or “Deliver Directly”
    * The VA will thank you, then ask you to rate your experience


11. Rate your experience by entering in a number from 1 to 5.

12. After the order has been delivered, use Outlook to view the most recently received email, containing a thank you message

### Deliver order after customer arrives
1. Open up Microsoft Teams and view the Virtual Agent notification indicating that the customer has arrived 
   * Navigation path: Open Microsoft Teams > Chat > Flow	


2. Using the Power App view orders for customers that have arrived
   * Navigation path: Teams icon > Curbside Pickup team > Curbside Pickup App tab > Select “Customer has arrived” in drop-down 


3. Select the order that matches the customer name and order number in the flow notification

4. Click the “Delivered” button

5. Click the “Confirm” button to confirm this action, order will disappear

### Cannot locate customer after customer arrives
1. Open up Microsoft Teams and view the Virtual Agent notification indicating that the customer has arrived 
   * Navigation path: Open Microsoft Teams > Chat > Flow	


2. Using the Power App view orders for customers that cannot be located
   * Navigation path: Teams icon > Curbside Pickup team > Curbside Pickup App tab > Select “Customer has arrived” in drop-down 


3. Select the order that matches the customer name and order number in the flow notification

4. Click the “Cannot locate” button

5. Click the “Confirm” button to confirm this action
   * Click the “Call” button to speak with the customer and find their location


6. After locating the customer, view orders that were marked as “Cannot locate”
   * Navigation path: “Cannot locate” in drop-down 


7. Click the order that matches the customer name and order number

8. Click the “Delivered” button

9. Click the “Confirm” button

### Customer arrives but has not checked in with Virtual Agent
1. Using the Power App view orders that are ready for the customer to pickup
   * Navigation path: Teams icon > Curbside Pickup team > Curbside Pickup App tab > Select “Packed orders” in drop-down 


2. Select the order that matches the customer name and order number

3. Click the “Arrived” button

4. Click the “Confirm” button to confirm this action

5. After confirming that the customer has arrived, view orders that were marked as “Customer has arrived”
   * Navigation path: “Customer has arrived” in drop-down 

6. Click the order that matches the customer name and order number

7. Click the “Delivered” button

8. Click the “Confirm” button

### Disclaimer
This application template (“Application”) is a sample and may be used with Microsoft Power Platform for dissemination of reference information only. This Application does not constitute audit, tax, consulting, business, financial, investment, legal or other professional advice, and you should consult a qualified professional advisor before taking any action based on the information herein. RSM US LLP (“RSM”), its affiliates and related entities are not responsible for any loss resulting from or relating to reliance on this Application by any person. Customer bears the sole risk and responsibility for any use of this app. RSM does not warrant that the app or any materials provided in connection therewith will be sufficient for any purpose. Sample data included in this Application are for illustration only and are fictitious. No real association is intended or inferred.
RSM US LLP is a limited liability partnership and the U.S. member firm of RSM International, a global network of independent audit, tax and consulting firms. The member firms of RSM International collaborate to provide services to global clients, but are separate and distinct legal entities that cannot obligate each other. Each member firm is responsible only for its own acts and omissions, and not those of any other party. Visit rsmus.com/aboutus for more information regarding RSM US LLP and RSM International. 
RSM, the RSM logo and the power of being understood are registered trademarks of RSM International Association. 
© 2020 RSM US LLP. All Rights Reserved.
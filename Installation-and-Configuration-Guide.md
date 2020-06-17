# Curbside Pickup Installation and Configuration Guide

## Required Technologies
* Microsoft Power Apps
* Microsoft Power BI
* Microsoft Teams
* Microsoft Virtual Agent
* Microsoft Dynamics 365 Sales Professional

## Power App Installation and Configuration Instructions
 1. ### Ensure your CDS environment has Sales Professional installed
 1. ### Download the CurbsidePickup_1_5_managed.zip file from GitHub
 1. ### Install the solution into your environment
      * Navigate to make.powerapps.com
      * Click 'Solutions' in the left pane, and then click 'Import' in the top pane
   ![Solutions / Import](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/1_2020-06-16%2017_00_18-Window.png) 
      * Click 'Choose File'
      * Select the CurbsidePickup_1_5_managed.zip file
      * Click 'Next'                                                                       
   ![Choose File and Next](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/2_2020-06-16%2017_06_57-Window.png)  
      * Click 'Next'
      * Click 'Import'                                                                   
   ![Import](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/3_2020-06-16%2017_09_31-Window.png)
      * Click 'Close'
      * The import will complete with two warnings. These will be addressed in the next section                   
   ![Close](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/4_2020-06-16%2017_18_11-Window.png)
1. ### Configure connections for flow
      * Navigate to make.powerapps.com
      * Click 'Solutions'
      * Select the Curbside Pickup solution
      * Click 'Edit'                                                         
![Solutions, Curbside Pickup, Edit](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/5_2020-06-16%2017_24_07-Window.png)
      * Select 'Order Created' and click on the name to open                   
![Select Order Created](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/6_2020-06-16%2017_27_14-Window.png)
      * Click 'Edit'                                                                
![Edit](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/7_2020-06-16%2017_29_19-Window.png)
      * Click action 1 and 4 to expand.                                                   
![Numbered Actions](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/15_2020-06-16%2019_20_07-Window.png)
      * Click 'Add new connection'                                 
![Add new connection](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/9_2020-06-16%2017_40_46-Window.png)
      * Click 'Sign in' and sign in with admin credentials                                             
![Sign in](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/10_2020-06-16%2017_44_18-Window.png)
      * Click action 2 to expand
      * Configure 'Interval' and 'Time unit' to set the estimated pickup time. This will be the amount of time added on to when the order is created                                                                      
![Add to time](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/11_2020-06-16%2017_48_09-Window.png)
      * Click action 3 to expand
      * Configure 'Destination time zone' to be your time zone                                
![Destination time zone](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/16_2020-06-16%2019_21_54-Window.png)
      * Click action 5 to expand
      * Repeat steps for actions 1 and 4, but sign in with an account to be used for sending emails
      * Click 'Flow checker' and ensure there are 0 errors or warnings, click 'Save', then click the back arrow                        
![Flow checker](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/19_2020-06-16%2019_31_23-Window.png)
      * Click 'Turn on'.                                                                                                     
![Turn on](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/14_2020-06-16%2018_45_12-Window.png)
![Flow on](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/20_2020-06-16%2019_36_51-Window.png)
      * If you receive an error, repeat the above steps and ensure that you click 'Save' before clicking the back arrow.










# Curbside Pickup Installation and Configuration Guide

## Required Technologies
* Microsoft Power Apps
* Microsoft Power BI
* Microsoft Teams
* Microsoft Virtual Agent
* Microsoft Dynamics 365 for Sales

## Power App Installation and Configuration Instructions
### 1. Install the solution into your environment
   * Download the [CurbsidePickup_1_7_managed.zip](https://github.com/RSMUSD365/PowerPlatform-CurbsidePickup/blob/master/CurbsidePickup_1_7_managed.zip) file from GitHub
   * Navigate to [make.powerapps.com](https://make.powerapps.com)
   * Click 'Solutions' in the left pane, and then click 'Import' in the top pane        
   ![Solutions / Import](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/1_2020-06-16%2017_00_18-Window.png) 
   * Click 'Choose File'
   * Select the CurbsidePickup_1_6_managed.zip file
   * Click 'Next'                                                                                                                      
   ![Choose File and Next](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/2_2020-06-16%2017_06_57-Window.png)  
   * Click 'Next'
   * Click 'Import'                                                                   
   ![Import](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/3_2020-06-16%2017_09_31-Window.png)
   * Click 'Close'
   * The import will complete with two warnings. These will be addressed in the next section                   
   ![Close](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/4_2020-06-16%2017_18_11-Window.png)
### 2. Configure connections for flow
   * Navigate to [make.powerapps.com](https://make.powerapps.com)
   * Click 'Solutions'
   * Select the Curbside Pickup solution
   * Click 'Edit'                                                         
![Solutions, Curbside Pickup, Edit](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/5_2020-06-16%2017_24_07-Window.png)
   * Select 'Order Created' and click on the name to open                   
![Select Order Created](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/6_2020-06-16%2017_27_14-Window.png)
   * Click 'Edit'                                                                
![Edit](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/7_2020-06-16%2017_29_19-Window.png)
   * Click action 1 and 4 to expand                                                   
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
   * Click 'Turn on'                                                                                                     
![Turn on](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/14_2020-06-16%2018_45_12-Window.png)
![Flow on](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/20_2020-06-16%2019_36_51-Window.png)
   * If you receive an error, repeat the above steps and ensure that you click 'Save' before clicking the back arrow
   * Return to the tab with the Curbside Pickup solution open, select 'Order Updated' and click on the name to open
![Order updated](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/21_2020-06-16%2019_45_48-Window.png)
   * Click 'Edit'                                                              
![Edit](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/22_2020-06-16%2019_49_50-Window.png)
   * Click action 2 to expand                                          
![Expand action 2](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/23_2020-06-16%2019_51_06-Window.png)
   * Click action 3 and 4 to expand                                                   
![Click action 3 and 4](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/24_2020-06-16%2019_52_47-Window.png)
   * Sign in with admin credentials for action 1
   * Sign in with email credentials for actions 5 and 6
![Sign in](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/25_2020-06-16%2019_54_58-Window.png)
   * Click 'Flow checker' and ensure there are 0 errors or warnings, click 'Save', then click the back arrow
![Back arrow](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/26_2020-06-16%2019_57_31-Window.png)
   * Click 'Turn on'                                                      
![Turn on](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/27_2020-06-16%2019_58_53-Window.png)
![Confirm on](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/28_2020-06-16%2019_59_55-Window.png)
   * If you receive an error, repeat the above steps and ensure that you click 'Save' before clicking the back arrow
### 3. Install Power BI
   * Download the [CurbsidePickupPowerBI.pbix](https://github.com/RSMUSD365/PowerPlatform-CurbsidePickup/blob/master/CurbsidePickupPowerBI.pbix) file from GitHub
   * Double click the file to open in Power BI Desktop, and select 'Transform data'         
![Transform data](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/29_2020-06-16%2020_29_05-Window.png)
   * Select the URL query, and paste your environments URL into the 'Current Value' box    
![URL](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/30_2020-06-16%2020_30_13-Window.png)
   * Select the SalesOrder query and click 'Edit credentials'                        
![Edit credentials](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/31_2020-06-16%2020_33_47-Window.png)
   * Sign in with your admin credentials, then click 'Close and apply'            
![Close and apply](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/33_2020-06-16%2020_36_20-Window.png)
   * Click 'Publish' and select a workspace                                 
![Publish](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/34_2020-06-16%2020_38_38-Window.png)
   * Navigate to app.powerbi.com, select the workspace you just published to, and click 'Reports'
   * Click the CurbsidePickupPowerBI report to open, then click 'Pin a live Page'                       
![Pin a live page](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/35_2020-06-17%2006_57_44-Window.png)
   * Create or select a dashboard to pin the report to 
   * In the workspace, in Datasets, click the ellipses, and under Scheduled refresh, set “Keep your data up to date” to On, set “Refresh frequency” to Daily, then select Apply                                               
![Refresh frequency](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/37_2020-06-17%2007_01_40-Window.png)
   * Navigate to the solution. Select 'Curbside Pick-Up App' and click the name to open
![Open canvas app](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/38_2020-06-17%2012_45_36-Window.png) 
   * Click 'Edit'                                                          
![Edit](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/39_2020-06-17%2012_47_08-Window.png)
   * Expand 'Power BI Screen', Select 'PowerBI1', click the ellipses, and click 'Delete'
![Delete powerbi](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/40_2020-06-17%2012_49_57-Window.png)  
   * Click 'Insert', 'Charts', 'Power BI tile'
![Insert powerbi](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/41_2020-06-17%2012_51_19-Window.png)
   * In the Data tab of options panel for the new Power BI tile, select the Workspace, Dashboard, and Tile properties (set in 'Pin a live Page' step)                                                                
![Connect powerbi](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/42_2020-06-17%2012_52_39-Window.png)
   * Send the Power BI tile to the back of the screen and resize to fill the screen
![Send to back and resize](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/43_2020-06-17%2012_54_21-Window.png)
   * Click 'File'                                    
![File](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/44_2020-06-17%2012_56_07-Window.png)               
   * Click 'Save'                                         
![Save](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/45_2020-06-17%2012_56_49-Window.png)
   * Click 'Publish'                                        
![Publish](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/46_2020-06-17%2012_57_21-Window.png)                                                                  
### 4. Install Virtual Agent
   * Download the [CurbsideChatbot_1_0_0_2.zip](https://github.com/RSMUSD365/PowerPlatform-CurbsidePickup/blob/master/CurbsideChatbot_1_0_0_2.zip) from GitHub
   * Navigate to [powerva.microsoft.com](https://powerva.microsoft.com)
   * Create a new bot with any name. This will install the required dependencies into your environment          
![Create bot](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/47_2020-06-17%2013_31_09-.png)
   * After the bot is created, navigate to [make.powerapps.com](https://make.powerapps.com)
   * Click 'Solutions' in the left pane, and then click 'Import' in the top pane        
   ![Solutions / Import](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/1_2020-06-16%2017_00_18-Window.png) 
   * Click 'Choose File'
   * Select the Virtual Agent file
   * Click 'Next'                                                                                                                      
   ![Choose File and Next](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/2_2020-06-16%2017_06_57-Window.png)  
   * Click 'Next'
   * Click 'Import'                                                                   
   ![Import](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/63_2020-06-18%2008_36_24-Import%20Solution%20-%20Copy.png)
   * Click 'Close'
   * Navigate back to solutions, select 'Curbside Chatbot' and click 'Edit'          
![Edit virtual agent](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/48_2020-06-17%2014_33_22-Power%20Apps.png)
   * Scroll down to select 'Notify Agent' and click 'Edit'
![Edit notify agent](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/49_2020-06-17%2014_38_21-Power%20Apps.png)
   * Sign in with admin credentials for actions 1, 2, and 3                         
![Sign in](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/50_2020-06-17%2014_39_27-Edit%20your%20flow%20_%20Power%20Automate.png)
   * Configure action 3 setting 'Recipient' to be the email address that store employees will use to access Microsoft Teams                                                                               
![Configure teams action](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/53_2020-06-17%2014_49_47-Edit%20your%20flow%20_%20Power%20Automate.png)
   * Save, run flow checker to ensure 0 errors or warnings, and click the back arrow
![Save](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/54_2020-06-17%2014_50_56-Edit%20your%20flow%20_%20Power%20Automate.png)
   * Click 'Turn on' and ensure that the flow turns on                                       
![Turn on](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/55_2020-06-17%2014_51_47-Edit%20your%20flow%20_%20Power%20Automate.png)
![Turn on confirmation](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/56_2020-06-17%2014_52_23-Edit%20your%20flow%20_%20Power%20Automate.png)
   * Navigate back to the 'Curbside Chatbot' solution, select 'Power Virtual Agents Flow Template' and click 'Edit'
![Edit flow template](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/65_2020-06-18%2008_41_24-Power%20Apps%20-%20Copy.png)
   * Sign in with admin credentials for action 1 and expand action 2                  
![Sign in and expand](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/66_2020-06-18%2008_42_40-Edit%20your%20flow%20_%20Power%20Automate%20-%20Copy.png)
   * Sign in with admin credentials for action 3                                  
![Sign in](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/67_2020-06-18%2008_44_17-Edit%20your%20flow%20_%20Power%20Automate%20-%20Copy.png)
   * Click 'Save', run the flow checker to ensure 0 errors or warnings, and click the back arrow
![Save, flow checker, back arrow](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/68_2020-06-18%2008_45_39-Edit%20your%20flow%20_%20Power%20Automate%20-%20Copy.png)
   * Click 'Turn on' and ensure that the flow turns on                        
![Turn on](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/69_2020-06-18%2008_46_39-Edit%20your%20flow%20_%20Power%20Automate%20-%20Copy.png)
![Confirm on](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/70_2020-06-18%2008_47_08-Edit%20your%20flow%20_%20Power%20Automate%20-%20Copy.png)
   * Navigate to [powerva.microsoft.com](https://powerva.microsoft.com) and select the 'Curbside Pick Up (US)' bot that was just installed into your environment                                                         
![Select bot](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/71_2020-06-18%2008_49_15-Power%20Virtual%20Agents%20-%20Home%20-%20Copy.png) 
   * Click 'Publish' in the left pane and click 'Publish'                                   
![Publish](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/72_2020-06-18%2008_50_25-Power%20Virtual%20Agents%20-%20Publish%20-%20Copy.png)
![Confirm publish](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/74_2020-06-18%2008_51_46-Power%20Virtual%20Agents%20-%20Publish%20-%20Copy.png)
   * Click 'Manage' to expand, click 'Channels', and click 'Custom website'           
![Custom website](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/75_2020-06-18%2008_52_22-Power%20Virtual%20Agents%20-%20Channels%20-%20Copy.png)
   * Copy the URL in between the quotes                                     
![Copy URL](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/76_2020-06-18%2008_53_19-Power%20Virtual%20Agents%20-%20Channels%20-%20Copy.png)
   * Navigate back to the 'Curbside Pickup' solution, select 'Order Updated' and click the name to open              
![Open order updated](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/77_2020-06-18%2008_55_38-Power%20Apps.png)
   * Click 'Edit'                                                                    
![Edit](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/78_2020-06-18%2008_57_37-Manage%20your%20flows%20_%20Microsoft%20Power%20Automate.png)
   * Click actions 2, 3, and 4 to expand                              
![Expand](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/81_2020-06-18%2009_00_30-Edit%20your%20flow%20_%20Power%20Automate.png)
   * Scroll down to the bottom of the email and paste the bots URL in between the quotes            
![Paste URL](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/82_2020-06-18%2009_01_44-Edit%20your%20flow%20_%20Power%20Automate.png)
   * Click 'Save'                                                             
![Save](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/83_2020-06-18%2009_03_41-Edit%20your%20flow%20_%20Power%20Automate.png)
### 5. Embed Canvas App in Microsoft Teams
   * Navigate to [teams.microsoft.com](https://teams.microsoft.com) and click 'Join or create a team' to create a team for Curbside Pickup                          
![Join or create a team](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/57_2020-06-17%2016_12_09-General%20(RSM%20RVM)%20_%20Microsoft%20Teams.png)
   * In the general channel, click the plus icon                       
![Plus icon](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/58_2020-06-17%2016_13_29-General%20(Curbside%20Pickup)%20_%20Microsoft%20Teams.png)
   * Search for "PowerApps" and click the PowerApps tab                         
![Powerapps tab](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/59_2020-06-17%2016_15_02-General%20(Curbside%20Pickup)%20_%20Microsoft%20Teams.png)
   * Click 'Add'                                                                     
![Add](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/60_2020-06-17%2016_15_40-General%20(Curbside%20Pickup)%20_%20Microsoft%20Teams.png)
   * Search "Curbside Pick-Up App", select the app that was just installed into your environment, and click 'Save'           
![Save](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/61_2020-06-17%2016_18_35-.png)
![Embedded app](https://raw.githubusercontent.com/RSMUSD365/PowerPlatform-CurbsidePickup/master/docs/images/62_2020-06-17%2016_20_42-.png)
### 6. Test Curbside Pickup Solution
   * Create a New Sales Order in Dynamics 365 for Sales. Note that the Potential Customer field must be a Contact with an email address and business or mobile phone number 
   * Ensure contact's email address receives an order confirmation email, and the order shows up under "Received orders" in the Curbside Pickup App 
   * Select the order under "Received orders", pack the order and confirm
   * Ensure contact's email address receives an order is ready for pickup email, and the order shows up under "Packed orders" in the Curbside Pickup App
   * Check in with Virtual Agent. After the check in process is completed, ensure that a flow notification is received in Teams informing that the customer has arrived, as well as the order shows up under "Customer has arrived" in the Curbside Pickup App
   * Note that if the customer is unable to check in with the Virtual Agent, the employee can manually indicate that the customer has arrived by clicking the Arrived button from the "Packed orders" view
   * Select the order under "Customer has arrived" and click the Delivered button to confirm that the order has been delivered
   * Ensure that a thank you email is sent to the contact's email address









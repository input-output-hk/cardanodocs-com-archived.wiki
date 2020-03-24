# CardanoDocs site documentation - test case scenarios 
## Check menu navigation

### Desktop navigation

1. Inspect all the menu items present
   * Expected output - all the menu items are present in the menu as per design specification
1. Check each menu item by clicking on them
   * Expected output - user taken to correct page and menu items are highlighted correctly

### Mobile navigation

1. Check hamburger menu
   * Expected output - opens and closes nav drawer
1. Inspect all the menu items present
   * Expected output - After the hamburger menu is opened all the nav menu items are present and visible as per design specification
1. Check each menu item by clicking on them
   * Expected output - user taken to correct page and menu items are highlighted correctly and nav drawer is closed
				
## Check keyboard navigation is implemented for the whole site
				
1.Using the arrow keys from the keyboard try and navigate the website	
   * Expected output: Keyboard support is implemented, user can navigate the website using the keyboard and the arrow keys				

## Verify that 404 error page exists and is displayed	
			
1. Navigate to an incorrect/non-existent url while viewing the page
   * Expected output: A 404 error page is displayed to the user letting him know that the selected navigation is not available/ the page does not exist/not found				

## Verify "Language picker" button is present and works

1. Verify that the "Language picker" button is present, visible and enabled	
   * Expected output: The button is present on the site - top right. Visible and enabled.				
2. Click the "Language picker" button	
   * Expected output: When clicked the button shows the available languages that the user can choose from to display the site in
3. Click one language from the "Language picker"
   * The site is displayed translated in the language chosen by the user

## Verify the "Theme picker" button is present and works 
1. Click the Theme picker button 
   * The site changes its color to the light theme, or the black theme, depending on what color the user has selected at the time of pressing the button
				
## Verify the "Search" functionality
1. Click on a menu item from the top level menu. 
  * The left hand side navigation menu appears. At the top of the left menu item the "Search bar" appears. 


### Displaying search results to the user  
1. Search for relevant content -> Enter text in the search bar and hit "Enter" or click the "Magnifier/Search" button:
   * User is taken to the search results page and the "search bar" will move to the right hand side of the screen on the same level as the "Search" title from the search results page. 
   
2. Search for content that is not on site:
   * If there is no search result zero search results will be displayed to the user and user can search again for other terms
3. Inspect how the search results appear: 
   * There is an information message on the screen letting the user know how many results are displayed on the page from the total available number of results. 
   * On the bottom of the page a "Next" button is present and once pressed will take the user to the next results page; also the message from above changes appropriately showing the correct number of results.

 

-----------------------------------------------------------------------------------------------------------
# Non functional requirements
## * If/when to integrate lighthouse - what metrics do we want to include?
    Using the chrome lighthouse Audit tool section gather metrics for current Website under development
     ** Metrics to be included are: 
           * audits for performance
                 ** Depending on scores of the site we should take action on code changing when: 
                        * Build under tests scores poorly - lower than 50% investigate with high priority
                        * Build performance is red or amber
                 ** No action or code changing when: 
                        * Build under tests scores ok - above 90% 
                        * Build performance is green
           * accessibility 
           * SEO - Besides lighthouse screaming Frog tool will be used

## * Browser Matrix - Define the supported browsers used for testing
  ### Desktop browsers: 
   * Latest Chrome, Firefox, Edge, Internet explorer

  ### Mobile browsers: Chrome, Safari, Native mobile browsers
     * Phones to be tested on: 
       ** Apple iPhone - Latest and previous iOS versions
       ** Samsung phones - Latest and previous version of Android
     * Tablets to be tested on: Samsung Galaxy Tab, Apple iPad 
     * Responsive design testing: 
          * Test on smaller and bigger screen devices

    * Mobile related testing to be done where possible on physical devices - if not possible Browserstack will be used for simulating mobile devices  


## * Google Analytics 
    ** Verify that - is it there, are page views firing and relevant metrics are gathered using google analytics
    ** Open the real-time analytics and make sure the events performed on the page are captured correctly by the google analytics

## * Performance testing: 
    * Site performance under various networks Slow 3G, Fast3G   
    * Site caching performance
    * Loading times under different browsers using various technologies

## * Website protocol:
     ** Verify that site must enforce HTTPS using valid certificate of authenticity
     ** Verify that the correct protocol is displayed and user is redirected to HTTPS when he tries to access HTTP version
     ** Valid certificate of authenticity is present on all browsers - desktop/mobile defined above

## * Accessibility - Based on W3C Standards the following Accessibility requirements can be defined: 
### Keyboard-Only User
* The keys to be supported for navigation use should be: Arrow Keys, Tab, Space bar, Enter. Combinations between these keys like Shift+Tab for navigating to previous items. 
 
* The keyboard-only user relies on the keyboard to navigate the website pages and activate elements on the page.  This user does not use a mouse.

* As keyboard-only user, I want to be able to reach the main navigation links with a keyboard so that I can determine the different areas of the site.
* As keyboard-only user, I want the ability to reach all links (text or image), form controls and page functions, so that I can perform an action or navigate to the place I choose.
* As a keyboard-only user, I want the ability to use the enter key to open the selected link so that every link on a page is accessible using a keyboard as it would be with a left mouse click.
* As keyboard-only user, I want to know where I am on the screen at all times so that I know what I can do and how to do it.


### Screen Reader User - Extension to be used on chrome: [Chromevox](https://chrome.google.com/webstore/detail/chromevox-classic-extensi/kgejglhpjiefppelpmljglcjbhoiplfn?hl=en-GB)
A screen reader is a tool that produces an auditory version of the page for users who are blind or who have low-vision.  Screen readers use the underlying code of the page to communicate page content, information about the type of elements on the page such as headings, form labels etc. so that these users can effectively use and interact with the website.

* As a screen reader user, I want to hear the text equivalent for each image conveying information so that I don’t miss any information on the page.
As a screen reader user, I want to hear the text equivalent for each image button so that I will know what function it performs.
* As a screen reader user, I want to understand know what each form label is for each form field so that I can effectively enter the correct information in the form.

* As a screen reader user, I want to know what the column and row headers for each table cell so that I can understand the meaning of the data.

### User with Low-Vision

* As a user who has trouble reading due to low vision, I want to be able to make the text larger on the screen so that I can read it.

### User with Color-blindness - Extension to be used on chrome [Colorblinding](https://chrome.google.com/webstore/detail/colorblinding/dgbgleaofjainknadoffbjkclicbbgaa?hl=en)
* As a user who is color blind, I want to have access to information conveyed in color so that I do not miss anything and I understand the content.
* As a user who is color blind, I want to links to be distinguishable on the page so that I can find the links and navigate the site.
* As a user who is color blind, I want to know what fields are required so that I can fill out the form.
Hearing Impaired User
* As a user who is hearing-impaired, I want a transcript of the spoken audio so that I can have access to all information provided in audio clips.
* As a user who is hearing-impaired, I want to turn on video captions so that I can understand what is being said in videos.


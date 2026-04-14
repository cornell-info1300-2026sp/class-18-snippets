# INFO 1300(SP25) - Activity - Class-18-Snippets-Practice

## Snippets Practice Implementation Notes

Use this activity repo to practice using snippets for the cookie banner and the thumbnail image gallery.

### Follow these steps to implement the cookie banner

1. Review the HTML and CSS for the cookie banner on the `index.html` page.
   
   - HTML: review the `elements` and `classes` used<br>
   - CSS:  review the `.banner` classes created<br>

2. Note the HTML & CSS for Interactivity

    - note the `id="cookie-banner"` to the `dialog` element <br>
    - note the `id="cookie-accept-button` to the `button` element <br>
    - note the `.hidden` class to the CSS

        `.hidden {
            display: none !important;
        }`

3.  Setup `index.html` to use jQuery
   
    - Add `jquery-3.7.1.js` file at the bottom of all the HTML pages - this is already in your `scripts` sub-directory:
   
        `<script src="scripts/jquery-3.7.1.js"></script>`

4.  Setup `cookie-banner.js` to code the JS interactivity

    - Create a `cookie-banner.js` file in the `scripts` sub-directory

    - Add `cookie-banner.js` file at the bottom of all the HTML pages - **after** the `jquery-3.7.1.js`:
   
        `<script src="scripts/cookie-banner.js"></script>`

5. Test that your `cookie-banner.js` script is loading

    - Use the `action:` console leg message snippet to add `console.log("cookie-banner.js loaded!");` to `cookie-banner.js`

    - `Inspect` the page and open the `console` top view the messages.

        The console should display the message `cookie-banner.js loaded!` if everything is setup properly.

6. Code the interactivity for the cookie banner using the autocomplete `event:` and `action:` snippets:

    - Copy in & comment out your Pseudocode from `pseudocode.text`:

        // when #cookie-accept-button is clicked<br>
        // &nbsp;&nbsp;&nbsp; add .hidden class to #cookie-banner
  
    - Use the  `event:` and `action:` snippets to complete the code

7.  Make the cookie banner fixed at the bottom of the page using:

    - `position: fixed;`<br>
    - `bottom: 0;`<br>
    - `z-index: 10;`

8.  Polish the interactivity 

    - use the `:hover` effect on the banner's `button` element
    - use the `cursor:` property on the banner's `button` element

9.  Clean up the code

    - remove `console.log` messages from JS

10. Validate the JS code
    
    - validate the JS by rerunning the interactivity 
    - no errors == validated (codespace messages OK)

### Follow these steps to implement the thumbnail image gallery

1. Repeat the same basic steps to code the thumbnail image gallery on the `popular.html` page

## VS Code and Development Server

- **To Code**: Open this repository as a Codespace on GitHub.
- **To View Site**: Start the web server by clicking "Go Live" in the bottom right-hand corner.
  - Once the web server has started, view the website in a web browser by clicking "Open in Browser".

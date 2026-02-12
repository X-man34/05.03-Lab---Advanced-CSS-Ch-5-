# CS208-starter-code

- Click Use this template, then click Open in a codespace.
- Open the terminal in your codespace.
- Run `npm install` to install the dependencies.
- Run `npm start` to start the server.
- When your application starts, the codespace recognizes the port the application is running on and displays a pop-up message to let you know that the port has been forwarded.
- Click the link in the pop-up to open your application in a new browser tab.
![Port forwarding pop-up](https://docs.github.com/assets/cb-30807/mw-1440/images/help/codespaces/codespaces-port3000-toast.webp)


# Citation

OK I thought this was going to be at least a slight challenge for the AI, but no, I just wrote one prompt and it have a perfect answer. It is stupid how well AI can solve this class. Part of my justification for using AI for everything is I am only minoring in CS (Majoring in ME) and have no expectation for needing to know HTML and CSS and JS later in life. Further, I have already made myself a website(hand coded) and am confident that should the need arise, I can teach myself what I need to know on the fly. 

Prompt:

```prompt
You are helping me with a intro cs web development lab. You must produce a html and css file that creates a webpage that meets the following requirements. 
========================
The following style rules should be added to styles.css:

The default fonts (in order of priority) should be Roboto, Helvetica, and sans-serif.

The heading "Comparison of Dealer Incentives and Loan Offers" should be 16px font using color #444444.

Define a container class with centered text, a 5 pixel margin, and a font size of 13px.

Each offer is defined in a <section> element with the class offer. Define the offer class so that:

Each offer is displayed inline-block, with a fixed width of 400 pixels, a 4 pixel margin, and centered text
Each offer has a 1 pixel solid border using color #cccccc

The offer title is defined in an <h2> element with offer-title class. Define the offer-title class so that:

The title uses 14px bold font with color #ffffff
The title's background is colored #00b3b3
The title has no margin and 15 pixels of padding

The offer contents are defined in a <div> element with class offer-contents. Define the offer-contents class so that:

Each offer content div has 20 pixels of padding and background color #fafafa

Define CSS rules such that all tables have the following styling:

The table should have a width of 100%, background colored #ffffff, and no border spacing
Header cells should use a 12px bold font with color #777777
Data cells should use a font lighter than normal weight with color #444444
Header cells should have 10 pixels of padding and no margin
Data cells should have 10 pixels of padding on the left and right, 20 pixels of padding on top and bottom, and no margin
Both header cells and data cells should left align text
Both header cells and data cells should have a solid bottom border of 1 pixel using color #f1f1f1

Define a final-value class that defines a bold font weight with color #2222ff.

=============================
I have attached an image of what the finalized webpage should look like, refer primarily to the text based instructions and secondarily to the image. 

Create any and all needed html and css files for this project. The form does not need any interactificy with js. 

```
![The image I used](lab6.3.png)
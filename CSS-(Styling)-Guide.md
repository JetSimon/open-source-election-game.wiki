Hello everyone, I am the developer of 2024 Christmas, The Dark King and The Dalek Trail mods, and this is a brief guide I have written up after my experience with Jet’s amazing new mod-making tool, Open-Source Election Game (OSEG.) Without further ado, here is my advice, tips and suggestions for how you should go about styling your mods on OSEG! 

# CSS Styling

Now, before I even get into CSS styling, I have to tell you that literally 100% of my knowledge just came from me searching stuff up. I have no coding experience and never learned it in any way – so remember that pretty much whatever you want to do, you can find a guide for online. You just have to seek it out! 

But, I will nonetheless show some of the most useful CSS styling code that I have found out in my experience. All CSS coding for OSEG is found in the ‘Custom Css’ tab. My first piece of advice is to order your CSS code as follows:

<img width="821" alt="Screenshot 2025-02-08 at 7 29 06 AM" src="https://github.com/user-attachments/assets/d7e4984a-df4d-4bd0-ac0a-4a6477f47279" />

This is just a good way of organizing your CSS code so you know what section you are styling each time. Closing stuff in /* and */ just turns them into a ‘comment’ which basically means the computer won’t read them and will ignore anything within that as it reads the code. 
Now before we get stuck into some snippets of code, I thought it’d be good to mention that every element on the screen on a webpage has some sort of ID basically, that can be found by right clicking and going to ‘Inspect’. For example, most of the text in a mod has the identifier tag of ‘p’:

<img width="925" alt="Screenshot 2025-02-08 at 7 29 13 AM" src="https://github.com/user-attachments/assets/ac56a374-97ca-449f-8061-6b041b86898f" />

This means that in our CSS code, we can write p {} and everything we put between the curly brackets will act upon any element with the tag of p – in this case, most of the text in any mod. This is how I change the fonts in my mods for example:

<img width="924" alt="Screenshot 2025-02-08 at 7 29 15 AM" src="https://github.com/user-attachments/assets/4f654c63-88b6-43c0-826d-f869b383545e" />

This is useful because anything you want to change, you can find the ID tag of via inspect, then put into CSS and use various properties (such as ‘font-family’ above) to stylize! 

So anyway, here are some useful code snippets of various bits and pieces you can change via CSS:

## General Text

We already went through changing the font of text elements using the font-family property, but there are a number of different properties you can use. For example, background-color can add a background to text, font-weight can determine if you want to bold your font or not, and there are a number of other font properties you can find by just starting to type font (they will appear in a list automatically in the coding box on OSEG.) 

<img width="939" alt="Screenshot 2025-02-08 at 7 29 21 AM" src="https://github.com/user-attachments/assets/efb5c003-c73f-4dcf-9844-7a4baa07ab2a" />

## Dropdowns

The tag for dropdowns is ‘select’. These are some useful properties you can set to style them, color determining the text color of dropdowns, font determining the font (the 100% at the front simply sets the size if you want to make it bigger or smaller), background-color determines the color of the dropdown box itself, border-radius rounds the corners by however much you set it to, and border-color is of course the border color. 

```css
select {
  color: rgb(0, 0, 0);
  font: 100% Georgia, sans-serif; 
  background-color: rgb(197, 135, 73);
  border-radius: 1mm;
  border-color: black;
}
```

You can also use the :hover class to influence what happens when a user hovers over dropdowns, such as in the following code snippet: 

```css
select:hover {
  color: rgb(255, 255, 255);
  font: 100% Georgia, sans-serif; 
  background-color: rgb(154, 96, 38);
  border-radius: 1mm;
  border-color: black;
}
```

Now once dropdowns are being hovered over, the font colour changes to white and the background color changes a bit as well. 
**IMPORTANT NOTE:** You must copy the same code snippets while changing the tags to ‘select#candidate’ because otherwise the styling will not impact the candidate selection dropdown for reasons I myself do not fully understand (apologies). 

## Buttons

Pretty much all the code you’ll need for styling buttons is as follows: 

```css
button { 
  color:rgb(0, 0, 0); 
  font: 100% Georgia, sans-serif; 
  background-color:rgb(197, 135, 73); 
  border-radius: 1mm;  
  border-color: black;
}
button:hover {
  color:rgb(251, 249, 249); 
  font: 100% Georgia, sans-serif; 
  background-color:rgb(88, 48, 7); 
  border-radius: 1mm; 
  border-color: red;
}
button:active {
  color:rgb(8, 8, 8); 
  font: 100% Georgia, sans-serif; 
  background-color:rgb(88, 48, 7); 
  border-radius: 1mm; 
  border-color: red;
}
```

button determines what all buttons will look like in their default state. 
button:hover determines what all buttons will look like when hovered over. 
button:active determines what all buttons will look like when clicked upon. 

All the properties used above have already been explained and remember you can search up for detailed guides online if you want to do fancier stuff like gradient backgrounds or even animations! 

## Map Background

The code snippet for determining the background behind the map in the mod is as follows: 

```css
svg#wrapper.Map {
  background-image: url(https://cdn.pixabay.com/photo/2020/05/30/16/48/namibia-5239552_1280.jpg);
}
```

You can set a different color by using just background-color if you do not want an image. 

## Question/Answer Screen 

The following code snippet covers pretty much all you’d want to do with this screen: 

```css
p.QuestionDescription {
  background-color:  
  font-family: 
}
.Answer label {
  font-family: 
}
.Answer label:hover {
  cursor: pointer;
  font-weight: normal !important;
  color: rgb(229, 255, 0);
}
.Answer label:active {
  font-weight: normal !important;
}
:checked + label {
  color: black;
  background-color: whitesmoke;
}
```

Now there is a little bit to unpack here. First, p.QuestionDescription – this is a way of styling a SPECIFIC element with its unique class with the p tag, in this case, the questions of the mod. Since they have a unique class of ‘QuestionDescription’, we can append that to the p tag as has been done to edit it. Once again you can pretty much put whatever properties here but most common ones would be background-color and font-family. 

We are doing a similar thing with “.Answer label” – by adding .Answer we target only the answers in the questions of the mod. You should already understand the :hover and :active appendages, but there are a couple more things to explain here. 

First, the cursor property – this is essentially what you can use to change the user’s cursor when they are hovering over the answers, for example, if you want their cursor to become a pointer hand you use ‘pointer’ as per the example above. 
Second, the use of !important – this is necessary if you want to have a custom font-weight (determines the boldness of the text) since by default, the answers bold when hovered over, meaning you need to add !important to your CSS code which will essentially override the default behaviour. 

Finally, use :checked + label to determine the formatting you want the answer to display once it is checked, so that even if it is not being actively clicked on or hovered over, it retains unique formatting from the other answers and is thus recognizable. 

## Scrollbars

Last but not least, the following code is how you can format the scrollbars of any mod:

```css
/* width */
::-webkit-scrollbar {
  width: 10px;
}


/* Track */
::-webkit-scrollbar-track {
  background: #e9efd2;
  box-shadow: inset 0 0 1.5px red;
}


/* Handle */
::-webkit-scrollbar-thumb {
  background: #4a4b4d;
  border: solid 1px rgb(255, 255, 255);
}


/* Handle on hover */
::-webkit-scrollbar-thumb:hover {
  background: #8c8b8b;
}
```

The in-written comments should be pretty self-explanatory! 

That’s about all for this guide, thank you for reading and happy modding everyone! 

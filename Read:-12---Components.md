## EJS Partials
* Used to help us to avoid repetition of the same code on several web pages
* i.e. you want to use the same header for multiple pages

Unlike **EJS Layouts**, **EJS partials** can work without the express-ejs-layouts module. **EJS partials** apply in cases like creating objects like `header`, `footer`, `div`.

Example: 

```<!-- this is my nav.ejs partial! -->
 
<div class="navbar">
 
   <%  var sections = sections || ['home'] %>
 
   <% sections.forEach(function(sec){ %>
 
       <div><a href="/<%= sec %>"><%= sec %></div>
 
   <% }); %>
 
</div>```
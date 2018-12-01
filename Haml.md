[Haml](https://github.com/haml/haml)

Installing Haml in rails: `gem install haml`

To change erb files in the app/views folder of a rails project you can run the following command which changes the extension from erb to haml: `app/views/account/login.html.erb → app/views/account/login.html.haml`

# Tags #
Write a tag by using the percent sign and then the name of the tag. This works for %strong, %body, %html, %p, %ul, %li etc. You do not need to close the tag as you would in standard html. Because `<div>` is such a common element, a tag without a name defaults to a div.

# Indentation #
Haml uses indentation to bring the individual elements to represent the HTML structure. A tag's children are indented beneath than the parent tag. Inentation is VERY important in haml. It must be consistent within a given document. Hard tabs and spaces can't be mixed, and the same number of tabs or spaces must be used throughout.

# Attributes #
Adding a class or an id to a tag is very simple in haml and it uses the same notation as used in CSS i.e. # for if and . for classes. Therefore:
`<div class='content'>Hello, World!</div>` -> `.content Hello, World!`

# Embedding Ruby code into Haml documents # 
An equals sign (=) replaces <%= %> and will output the result of the code. 
A hyphen (-) replaces <% %> and  will run the code but not output the result. 
```
%p
  Date/Time:
  - now = DateTime.now
  %strong= now
  - if now > DateTime.parse("December 31, 2006")
    = "Happy new " + "year!"
```

# Examples #
From:
```
<div id='content'>
  <div class='left column'>
    <h2>Welcome to our site!</h2>
    <p><%= print_information %></p>
  </div>
  <div class="right column">
    <%= render :partial => "sidebar" %>
  </div>
</div>
```
To: 
```
#content
  .left.column
    %h2 Welcome to our site!
    %p= print_information
  .right.column
    = render :partial => "sidebar"
```

From:
```
<% @posts.each do |post| %>
  image_tag(<%= @post.image %>)
  <%= @post.caption %>
```
To:
```
 -@posts.each do |post|
   =image_tag post.image
   =post.caption
```

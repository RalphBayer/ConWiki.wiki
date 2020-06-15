# Headers
Headers are ways to denote sections of your article. For example, on this wiki The first word is a bold 'Headers', this denotes the current topic of the article.

In ConWiki there are 3 ways to create headers using markup.

1.
   > Main Heading 
   >
   > \=\=\=\=\=\=\=\=\=\=\=\=
   >
   > Sub Heading
   > 
   > \-\-\-\-\-\-\-\-\-\-\-

2.
   > \# Main Heading
   >
   > \#\# Sub Heading

3. 
   > \# Main Heading \#
   >
   > \#\# Sub Heading \#\#


# Block quotes
The term block quotes is pretty self explanatory so I won't explain them.
There's only one way to create block quotes

1.
    > \> This is the first line in a block quote.
    >
    > \> This is the second line.
    >
    > \> Make sure to put a '\>' after each sentence for a line break.


# Lists
There are two types of lists. Ordered lists and unordered lists.

## Unordered lists
For unordered lists, you can use either the \*, \+ or \- symbols in the same way.
> \+ item 1
> 
> \+ item 2

Becomes
> + item 1
>
> + item 2

## Ordered lists
For ordered lists simply place a number followed by __.__ before the item in the list.
> \1. item 1
> 
> \2. item 2

Becomes
> 1. item 1
> 2. item 2

## Nested lists
Nested lists are where an item in a list can be a list it self. To do this add 4 spaces or an indent after the new list.
> \+ item 1
>
> &nbsp;&nbsp;&nbsp;&nbsp;\+ sub item 1
>
> &nbsp;&nbsp;&nbsp;&nbsp;\+ sub item 2
>
> \+ item 2

Becomes
> + item 1
> 
>     + sub item 1
>     + sub item 2
>
> + item 2


# Horizontal rules
Horizontal rules are styled lines that appear across the entire width of the screen. It looks like this.
***
You can create horizontal rules by using either one of the methods below.

1.
    > \* \* \*
2.
    > \*\*\*
3.
    > \*\*\*\*\*
4.
    > \- \- \-
5.
    > \-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-


# Links
ConWiki can link to other websites, pages on ConWiki or different articles.

#### Link to other websites
to create a link to another website write the following syntax.
> \[Text]\(url/for/website)

this becomes
> [Text](https://github.com/RalphBayer/ConWiki/wiki)

***
#### Links to ConWiki articles
However if you want to link to a article on ConWiki then write the following syntax -
> \[Article name]\(/article/article_name)

***
#### Links to official ConWiki pages
To link to an official ConWiki page (not an article) write the following syntax -
> \[Text](/page_name)

For example to link to the ConWiki about page -
> \[about]\(/about)

# Images
Images have a very similar syntax to links.

> \!\[text if the image doesn't load]\(path/to/image/file_name.png)

However sometimes if your photo is in a different directory from ConWiki then it might have problems loading.
Because of this I recommend moving your photos to ConWiki/static/images. If you do this they will load with out errors and are quicker to reference. For example if you moved your photo to ConWiki/static/images then write -
> \!\[text if the image doesn't load]\(./static/images/file_name.png)


# Emphasis
Emphasis involves making text appear italic or bold. 

# Italic text
There's 2 ways -

1.
    > \* italic text \*
2.
    > \_ italic text \_

# Bold text
There's 2 ways -

1.
    > \*\* italic text \*\*
2.
    > \_\_ italic text \_\_


# Back slash
A lot of the time you might want to use special symbols without editing the page with markup.
To do this simply put a backslash before any symbol you want.

for example if I wanted to create a math's equation but I didn't want the \+ symbol to create a list I would write it as -
> 1 \\\+ 2 = 3

Which would become - 
> 1 \+ 2 = 3
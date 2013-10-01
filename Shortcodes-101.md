
### Overview ###

OpenCart shortcodes based on WordPress shortcodes and share similiar format. The first modification of WordPress shortcodes is by [rempong](http://forum.opencart.com/viewtopic.php?f=23&t=110892) at OpenCart forum. We learn, modificate and extend it into more robust implementation. 

Since OpenCart shortcodes based on Wordpress, we suggest you to read Wordpress [Shorcodes API](http://codex.wordpress.org/Shortcode_API) to get comprehensive understanding.

In quick explanation, when a shortcode is inserted in a OpenCart post or page, it is replaced with some other content. In other words, we instruct OpenCart to find the macro that is in square brackets ([]) and replace it with the appropriate dynamic content, which is produced by a PHP function.

### Format ###
Shortcodes available in to type:<br/>
**Self-closing:**

    [link_product id="x" path="xy_xz" /]

**Enclosing:**

    [link_product id="x" path="xy_xz"]custom text[/product_link]


Shortcode contain three parameters that passed to the shortcode callback function.

1. **Tag** : link_product
2. **Arguments** : id, path
3. **Content** : "custom text" 

### Limitation ###
**Unclosed Shortcodes**

Common usage of self-closing shortcodes is without "/", but it's not a good practice because it will give you an issue when using multiple self-closing and enclosing at same post.

    [tag]
    [tag]
       CONTENT
    [/tag]

Keep consist to write self-closing shortcode with "/" and it works.

    [tag /]
    [tag]
       CONTENT
    [/tag]

**CKEditor Behaviour**

CKeditor tend to put a formatting code or html entities into shortcodes that make it not work.

What we see on editor:

    [link_product id="42" /]

When we see the source code:

    [link_product&nbsp;id="42" /]

Extra *&amp;nbsp;* at code above make shortcodes fails.
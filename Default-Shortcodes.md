
### # product_link ###
**Description** 

Generate link to product page with or without the category and manufacture parent. Return the product name or use custom text.
Similiar to OpenCart API:

    $this->url->link('product/product', 'product_id=xx', 'SSL');


**Code Format**

Self-closing:

    [link_product id="xx" path="xx_xx" brand="xx" /]

Enclosing

    [link_product id="xx" path="xx_xx" brand="xx"]custom text[/product_link]

**Attributes**

- **id**: product id
- **path** : category path
- **brand** : manufacturer id
- **ssl** : use ssl? option: 0, 1 default: 0
- **title** : link title

> If you use Path and Brand at same time, parent link is the category


**Examples**

    [link_product id="44" ssl="1" /]
	--Similiar to--
	<a href="<?php echo $this->url->link('product/product', 'product_id=44', 'SSL'); ?>">Macbook Air</a>

	Buy our [link_product id="44" path="20" title="Limited hot item!" /]product[/link_product] now!
	--Result--
    Buy our <a href="<?php echo $this->url->link('product/product', 'product_id=44', 'SSL'); ?>" title="Limited hot item!">product</a> now!

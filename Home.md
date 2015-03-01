### Magento RWD theme

Trimmed features:

- category page
    - Todo:
        - hide add to cart
        - hide add to wishlist
        - hide add to compare
    - Solution:
        - rewrite `template/catalog/product/list.phtml` which most likely completely rewritten by client's request

- product page
    - Todo:
        - hide add to cart
        - hide add to wishlist
        - hide add to compare
        - hide stock status
        - hide qty
    - Solution:
        - via layout xml

- global
    - Todo:
        - hide newsletter
        - hide compare products
        - hide recently viewed
        - filter footer for unneeded links
            - customer service
            - privacy policy
            - search terms
            - account
        - hide welcome message
        - hide cart
            - do not allow access to "checkout"
        - hide account
            - do not allow access to "customer account"
    - Solution:
        - ...
# Message parser

This article defines the flow, expected structure and rules that will be used by the message parser. If some error is found or modification is needed, please open an issue.

## Flow 

![Activity diagram for parsing messges](http://plantuml.com:80/plantuml/png/VOwnRW8n44Jx-uejuPhhGKgT0XgW9CKAxt4hsNkMFKJmzx4F229156x6R_PD1YSqH8kDiAF3Q103uH9bMLBjPv0pkkXPRKuOn4fQw5Jf-lLRuKnR9BNZHo74Pxbt1mJ_h_gvMw_ULiF9GsFPrfKdoHZwBIyNJ0AgwFEXEwE1ZzAr4v4hekRLX1ZWmn3AWFpI6_GiRc-F88bdYFip8Wg3-Z6Hb6kJvEjsZMPjrywl83jNrG_df3IdVPCnnkO7)

## Expected structure

- Text message: text/plain
- Pure HTML messge: text/html
- HTML with images: multipart/related
    + text/html
    + image/* ...
- Pure HTML and text alternative: multipart/alternative
    + text message
    + Pure html message
- HTML with images and text alternative: multipart/alternative
    + text message
    + HTML with images
- Text or html with attachsments: multipart/mixed
    + Text or html
    + */* attachs ...
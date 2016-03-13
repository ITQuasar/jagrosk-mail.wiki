# Message parser

This article defines the flow, expected structure and rules that will be used by the message parser. If some error is found or modification is needed, please open an issue.

## Flow 

![Activity diagram for parsing messges](http://plantuml.com:80/plantuml/png/VOuzRm8n44HxViMMSCtrYKITWZIGaXGhlCUjPEzPze3WtsCVEH0VIZlxPjvcSCACw6Cjx6Wt6CH0E4VvBAbsSyW9RVIijY3qOYKjTAfqFTqgd6c3fBPV5a9ybgdR8_YNwjVFz-hVQZXuQ2o_jKayGznR-pXE5NiScHWDl9Us6ObS4JMl9iJWNH-AExzL1Zs9szezO0z9nj2ZFFqHXK7Ta4ZAukZv_LkaUTCsYol8pbKxO_AEMdFQpJA6U040)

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
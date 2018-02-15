Used to display an article

## Additional Plug-ins needed

**Code Pack (5 plug-ins)** - [https://www.seblod.com/store/extensions/1854](https://www.seblod.com/store/extensions/1854)

**Joomla! Article** - [https://www.seblod.com/store/extensions/40326](https://www.seblod.com/store/extensions/40326)

**SEBLOD Form & List Pack (2 plug-ins)** - [https://www.seblod.com/store/extensions/8538](https://www.seblod.com/store/extensions/8538)

**SEBLOD Fields** - https://www.seblod.com/store/extensions/19160

## Fields

### Main Body

**Orchard Article CSS** - (code - CSS)

provides the CSS needed to layout the page fields

```
.headerImage
{
    width: 100%;
    padding-bottom: 56.25%;  
    margin-bottom: -28%;

}

.headerImage div
{
    width: 100%;
    padding-bottom: 56.25%;  
    margin-bottom: -28%;
    background-image: url('/$cck->getValue('orchard_header_image');');
    background-repeat: no-repeat;
    background-size: cover;
}

.orchardArticle h2
{
    margin: 0.75rem 0 0;
}
```
**url('/$cck->getValue('orchard_header_image');** - is provided by Orchard Header Image Field

1 | Blank | Blank
---- | ---- | -----

2 | None | None
---- | ---- | -----

3 | Default | Blank
---- | ---- | -----

4 | Public | None
---- | ---- | -----


**Div Start** - (Div)

1 | Blank | Blank
---- | ---- | -----

2 | None | None
---- | ---- | -----

3 | Default | orchardArticle
---- | ---- | -----

4 | Public | None
---- | ---- | -----

**Div Start(2)** - (Div)


1 | Blank | Blank
---- | ---- | -----

2 | None | None
---- | ---- | -----

3 | Default | headerImage row-fluid
---- | ---- | -----

4 | Public | None
---- | ---- | -----


**Div Start(3)** - (Div)

1 | Blank | Blank
---- | ---- | -----

2 | None | None
---- | ---- | -----

3 | Default | headerImage span12
---- | ---- | -----

4 | Public | None
---- | ---- | -----


**Div End (3)** - (Div)

1 | Blank | Blank
---- | ---- | -----

2 | None | None
---- | ---- | -----

3 | Default | Blank
---- | ---- | -----

4 | Public | None
---- | ---- | -----

**Div End (2)** - (Div)

1 | Blank | Blank
---- | ---- | -----

2 | None | None
---- | ---- | -----

3 | Default | Blank
---- | ---- | -----

4 | Public | None
---- | ---- | -----

**Article Title** - (Text)

1 | Blank | Blank
---- | ---- | -----

2 | None | Heading
---- | ---- | -----
&nbsp; | &nbsp; | Heading = H2

3 | Default | Blank
---- | ---- | -----

4 | Public | None
---- | ---- | -----


**Article Aurthor** - (Text)

1 | Blank | Blank
---- | ---- | -----

2 | None | HTML
---- | ---- | -----
&nbsp; | &nbsp; | HTML = \<strong\>Written By: \*value\*\</strong\>

3 | Default | Blank
---- | ---- | -----

4 | Public | None
---- | ---- | -----

**Article Fulltext** - (Wysiwyg Editor)

1 | Blank | Blank
---- | ---- | -----

2 | None | None
---- | ---- | -----

3 | Default | Blank
---- | ---- | -----

4 | Public | None
---- | ---- | -----
  
# Table of Content  

1. [Paragraphs formatting](#Paragraphs-formatting)  
1. [Code](#Code)  
1. [Tables](#Tables)  
1. [Links](#Links)  
1. [Pictures](#Pictures)   
   
# Paragraphs formatting
## Headers
```
# H1
## H2
### H3
#### H4
##### H5
###### H6 
Plain text
```
# H1
## H2
### H3
#### H4
##### H5
###### H6 
Plain text
  

## Emphasis
`Plain text. _Italic_ text. **Bold** text. _**Bold and italic**_ text.`  
Plain text. _Italic_ text. **Bold** text. _**Bold and italic**_ text.

## Newline
Use **two spaces** to force a line return.  

## Lists
Use **bullet lists** when:
* The reading order of each element in the list is irrelevant.
  * nested info
  * other nested info
* You want to avoid writing one enormous, hard to read, hard to remember, boring, unappealing sentence.

Use **numbered lists** when the order in which each list element is presented is important. For example:
1. Step 1  
   1. Step 1.1  
   1. Step 1.2  
1. Step 2
1. Step 3

# Code

You can create **inline** `foo` code, or **block** code.  
```
/* This is a SQL code sample */  
SELECT o.customer  
    , sum(o.revenue) as order_total  
FROM ORDERS o  
WHERE UPPER(o.customer) LIKE 'C%' /* Customer name starts with C */
GROUP BY o.customer 
ORDER BY o.customer /* Sort results alphabetically */
```
  
# Tables
Tables are a great way to organize and summarize information!

| Movie ratings      | Movie 1 | Movie 2 | Movie 3 |
| :---               | :---:   | :---:   | :---:   |
| _Bianca_           | 2       | 4       | 3       |
| _Ross_             | 1       | 5       | 1       |
| _Gwen_             | 4       | 3       | 2       |
| **_Tot. ratings_** | **7** | **12** | **6** |  

_Movie ratings provided by each study participant_  
    
# Links

## Internal links
Head back to the [First section](#Paragraphs-formatting) of this wiki page.

## External links
Check out  the github-flavored markdown [reference guide](https://github.github.com/gfm/), or [this markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
  
# Pictures

![teapot](https://images.unsplash.com/photo-1615205597144-5c7c885291d2?ixlib=rb-1.2.1&ixid=MXwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHw%3D&auto=format&fit=crop&w=200&q=80)  
_Royalty-free sample image_  
 
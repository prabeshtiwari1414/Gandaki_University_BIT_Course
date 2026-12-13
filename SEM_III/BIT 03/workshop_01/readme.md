css types:
inline css: We used style attribute in the element
internal css
external css

general sibiling selector (~)
Adjacent subiling selector (+)
pseudo element selector (:)
pseudo class selector (::)
grouping selector

<a>
<p>
<div>
<section>
<main>
<body>


Flexbox Layout techniques:
properties:

display: flex;   // parent element   imop 
fex: 1;      //( child)

flex-wrap: wrap;   // parent element   imop: responsive
flex-direction: row; // parent element
flex-flow: wrap row; // parent element

justufy-content:start; // parent element
justufy-content:end; // parent element
justufy-content:center; // parent element
justufy-content:space-between; // parent element
justufy-content:space-evenly; // parent element
gap: 2rem;  //parent

align-item: start;

flex-grow:1;child
flex-shrink:1;child
flex-basis:200px;child
flex:1 1 400px; child (imp)   responsive


Float layout techniquest

overflow:hidden; parent

width: 50%;   child
float:left|right; child

break point:
480px  x-sm
600px  sm      android and IOS
768px           Tablet
992px       laptop
1200px          desktop
1400px          HD  , TV




For responsive:
@media screen only(max-width:480px)

@media (max-width:992px)
{

}
@media (max-width:768px)
{

}
@media (max-width:600px)
{

}
@media (max-width:480px)
{
    selector{
        width: 100%;
    }
}


github.com/its-dammar



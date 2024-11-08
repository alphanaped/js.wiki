Welcome to the js wiki!

# DOM Tree Traversing

JS store web page in Tree Data Structure called DOM Tree
for creating DOM Tree, JS first parse HTML, create an Document Object and 
inject this Document Object into window Object. Every HTML Element become
the key of the Document Object and its value also other sub Object

1. `document.getRootNode()` return the DOM Root Node
2. `anyObject.childNodes` return all child Nodes of anyObject
3. `anyObject.children` skip all text Nodes and return only Element Nodes of anyObject
4. `anyObject.parentNode` return parent node of anyObject
5. `anyObject.nextSibling` return next sibling of anyObject
6. `anyObject.nextSibling.textContent` return text Content of next sibling of anyObject
7. by default browser set `*{white-space: normal}` to ignore text note e-g new line + space
8. to view all text Node e-g `\n + space ` in browser then set `*{white-space: pre}`
9. `anyObject.nextElementSibling` will ignore text Node and return only Element Node
10. `anyObject.parentNode.parentNode` return parent of parent of anyObject and its called chaining
11. `document.body` return the body of Document Object
12. `querySelector('anyObject')` will anyObject as an parent and search in its all child for 1 element
13. `Root Element`
14. `text Node \n + space`


# Class List
1. `anyObject.classList` return DOMTokenList of all classes of anyObject
2. `anyboject.classList.add('classNameToAdd')` add class to DOMTokenList of anyObject
3. `anyObject.classList.remove('classNameToRemove')` remove class from DOMTokenList of anyObject
4. `anyObject.classList.contain('classNameIfExist')` check class classNameIfExist in DOMTokenList of anyObject
5. `anyObject.classList.toggle('calssName')` check class className if exist then remove else add to DOMTokenList of anyObject 
6. css classes specificity e-g, first implemented first class from DOMTokenList and then next and so on

# Create HTML Elements using JS

`anyObject.innerHTML` return inner HTML of anyObject, used when you've html in text form and used as innerHTML of text form
## Best Way to Create and add HTML Element
1. `document.createElement('p')`
2. `document.createTextNode('content for above paragraph')` its long way but look for shorter one not used
3. `anyObject.textContent` will add content to created element in above is P tag
4. `anyObject.appendChild('createdAnyObject')` same as `anyObject.append('createdAnyObject')` but its old way
5. `anyObject.append('createdAnyObject')` added CreatedAnyObject at the end of the anyObject
6. `anyObject.prepend` added CreatedAnyObject at the start of the anyObject
7. `anyObject.remove` remove anyObject from DOM Tree
8. `anyObject.before('addBeforeAnyObject')` will add addBeforeAnyObject object to anyObject
7. `anyObject.after('addAfterAnyObject')` will add addAfterAnyObject object to anyObject

### Create and add element to DOM Tree by Tough way


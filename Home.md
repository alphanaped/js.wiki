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
1. `anyObject.classList`
2. `anyboject.classList.add('classNameToAdd')`
3. `anyObject.classList.remove('classNameToRemove')`
4. `anyObject.classList.contain('classNameIfExist')`
5. `anyObject.classList.toggle('calssName')`

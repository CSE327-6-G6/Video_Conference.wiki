Flutter Coding Conventions Guidelines -> https://github.com/flutter/flutter/wiki/Style-guide-for-Flutter-repo  
Dart Documention Generator-> https://github.com/dart-lang/dartdoc#dartdoc

***

## Naming Conventions:  
* Constants: **camelCase**  
* Functions: **camelCase**  
* Class: **PascalCase**  
* Files and Folder: **snake_case**  

## Folder Structure: 
UI and Business logic must be kept in separate files at all times.  
**Demo Structure:**

***

src  
> utils  
> > helper1.dart

> models  
> > model1.dart

> template_widget  
> > base_widget.dart

> page 
> > page1  
> > > widget  
> > > > card.dart  
> > > > button_animation.dart

> > > page_ui.dart  
> > > page_logic.dart  

main.dart

***


## Formatting and Indentation: 
Tabs are to be used for indentation.

## If Statement:  
`if(condition){  `  
    `statement;  `  
`}`

## Function:  
`<returnType> functionName (<type> param){  `  
    `statement;  `  
    `return _item;  `  
`}`    

## Test:  
`void main(){`  
   `test('description', () {`  
      `var _result = _callFunction();`  
         `expect(*_result.actual, *result.expected)`  
      `})`  
   `}`  


## Test (Asynchronous Fucntions):  
`void main(){`  

    `await _callFunction().then((value) => {`  
        `test('description', () async{`  
            `expect(*value.actual, *value.expected)`  
        `})     `  
    `})`  
`}`  


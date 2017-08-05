_**WORK IN PROGRESS: nothing described here should be considered as definitive or mandatory**_
## Indentation

* Proposal 1

    Use two space characters for each indentation level
    ```PHP
    if ( true ){
      echo true;
    } else{
      echo false;
    }
    ```

* Proposal 2

	Use one tab per indentation level (rendered as 4 spaces in GitHub)
	```PHP
	if(true){
		echo true;
	} else{
		echo false;
	}
	```

## Trailing white spaces

* Proposal 1

    Lines must be trimmed of any trailing white spaces

## Line length

* Proposal 1

    Lines must be limited to 80 characters

* Proposal 2

	Lines should have a length of less than 80 characters where possible. The maximum length for one line is 120 characters.

## Variables, functions, methods and class naming

* Proposal 1

	```PHP
	var $thisVariable;
	function thisFunction(){}
	class thisClass { 
		function thisMethod(){}
 	}
	```

* Proposal 2

	```PHP
	var $thisVariable; // camelCase
	function this_function(){} // lower-case & underscore ('_')
	class ThisClass { // UpperCamelCase (PascalCase)
		function ThisMethod(){} // UpperCamelCase (PascalCase)
	}
	```
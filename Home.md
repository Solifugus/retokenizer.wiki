# Overview

The ReTokenizer is a JavaScript module for lexical analysis of programming code.  It is also arguably or almost a Grammar Parser.  In future versions, I will likely complete that process as to make it relatively easy to write new programming languages interpreters using this.  

This began with my frustration over tokenizers splitting up text according to specified characters but eating those characters in the process.  It's often critical to know what was split by commas and what was split by semicolons, for example.  Over time, I enhanced this in various ways to reduce coding necessary to interpret after tokenization.  

Only recently did I realize that it's arguably or at least almost also a Grammar Parser.  In years past, I used Lex and Yacc to code interpreters for contract logic and a simple BASIC language interpreter (all in C).  I also wrote a simple lexer/parser for an experimental language concept, in pure C with no dependencies.  These tools are extremely helpful.  While the utility of tokenizing is obvious, the construction of a grammar parser is very humbling.  There is nothing in life that made it more clear to me just how difficult true logic is for the human mind.  We live mostly in illusion of intelligence.

# Use

The package includes an "example.js" for Node.js to illustrate.  You simply pass in some code and the syntax specification to get a token structure in return.  

The example:

	#!/usr/bin/nodejs

	tokenizer = require('./retokenizer.js');

	// Contract Logic Syntax
	syntax = {
	  label:'statement',
	  splitters:[' ','if','then','else'],
	  removes:[' '],
	  enclosures:[{
		  opener:'(', escaper:'\\', closer:')',
		  syntax:{
			  label:'condition',
			  splitters:[' ','and','or','not','including','excluding','>=','>','<=','<=','<','=','+','-','*','/','%','/[0-9]+/'],
			  removes:[' '],
			  enclosures:[{ opener:'"', 'escape':'\\', closer:'"' }]
		  }
	  }]
	};

	let code = "if (plan = premium * 450) then (services = best excluding exclusives)";
	let tokens = tokenizer(code,syntax);
	console.log( JSON.stringify(tokens,null,'  ') );

# Syntax Specification

A syntax specification is an object (like the one in the example) that defines what characters or terms split up tokens and what might enclose areas with optionally different syntax specifications (sub-syntaxes).  

* "label" is just a name for the syntax level.
* "splitters" is an array of characters or terms to identify.  When found in the code, these are perceived as tokens and whatever is between them are consolidated also into tokens of their own.  Any splitter that begins and ends with a forward slash ("/") will be interpreted as a regular expression. 
* "removes" is an array of splitters not to keep.  It should also be in the "splitters" array (the order might be important).  These will split tokens but will not be retained as tokens themselves.
* "enclosures" specifies a sub-syntax area.  The following may be specified.  If a (sub)syntax is not specified, whatever in between the opener and closer is perceived as a single token.
** "opener" is whatever begins the sub-syntax area.  For example, a left parenthesis, bracket, quote, etc.
** "closer" is whatever closes the sub-syntax area.  For example, a right parenthesis, bracket, quote, etc.
** "escaper" is the character used to escape within the sub-syntax area.  If put before an instance of the closer, that instance of the closer will not be perceived as the closer.  Similarly, the escaper can escape itself.
** "syntax" is a sub-syntax specification.  This may be a whole other syntax specification object or may even point to the same syntax specification, for a recursive grammar.  For example, a left and right parenthesis enclosure may point to itself as one of its own constituent enclosures... enabling, infinite recursive logical or mathematical evaluations, for example.

# Roadmap

In terms of lexical analysis (tokenizing textual code), the Roadmap for the ReTokenizer tool is going to be most based on scratching whatever itches may arise.  However, I am feeling the itch and eyeing some uses for turning ReTokenzer into a full blown Grammar Parser, as well.  However, I need to think about how best to do this.  

Currently, my thoughts are converging around adding a "grammars" array to each syntax level, each holding a token "pattern" with associated "evaluator".  The "pattern" would be a a grammar structure pattern--a pattern of tokens.  The "evaluator" associated to each "formula" would be a function accepting the so-patterned tokens as parameters and returning a token object containing the grammar pattern's label and whatever value the function is designed to return.  The following example illustrates:

Perhaps if splitters are optionally objects, each with "type" and "label" attributes.  Those entered as strings would be internally converted to objects where the type is "literal" and the label is the string value itself.  Require regular expression splitters to be fully defined as an object.  I am still thinking here..

    syntax:{
        label:'math',
        splitters:[' ','+','-','*','/','(',')']
        grammars:[
            {
                label:'addition',
                pattern:[{},'+',{}],
                evaluator:(pattern)=>{ return {label:'addition',value:Number(pattern[0])+Number(pattern[2])}; }
            },
            {
                label:'subtraction',
                pattern:[{},'-',{}],
                evaluator:(pattern)=>{ return {label:'subtraction',value:Number(pattern[0])-Number(pattern[2])}; }
            }
        ]
    }

This is not perfect.  It is incomplete.  In the example above, I use empty objects as wildcards in the pattern definitions.  This is fine except that it needs to be enhanced with more definition capability.  In the example above it would be better to allow only numeric digits, in the wildcard areas of the patterns.  We might also want to ability to specify variable names or variable names excluding keywords.  There isn't much thinking needed for this.  It's just not my priority at the moment.  I could likely add and test this capability in a couple of hours, when the need or impetus arrives.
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
	  enclosures:[{
		  opener:'(', escaper:'\\', closer:')',
		  syntax:{
			  label:'condition',
			  splitters:[' ','and','or','not','including','excluding','>=','>','<=','<=','<','=','+','-','*','/','%'],
			  enclosures:[{ opener:'"', 'escape':'\\', closer:'"' }]
		  }
	  }]
	};

	let code = "if (plan = premium) then (services = best excluding exclusives)";
	let tokens = tokenizer(code,syntax);
	console.log( JSON.stringify(tokens,null,'  ') );

# Syntax Specification

A syntax specification is an object (like the one in the example) that defines what characters or terms split up tokens and what might enclose areas with optionally different syntax specifications (sub-syntaxes).  

* "label" is just a name for the syntax level.
* "splitters" is an array of characters or terms to identify.  When found in the code, these are perceived as tokens and whatever is between them are consolidated also into tokens of their own.  
* "enclosures" specifies a sub-syntax area.  The following may be specified.  If a (sub)syntax is not specified, whatever in between the opener and closer is perceived as a single token.
** "opener" is whatever begins the sub-syntax area.  For example, a left parenthesis, bracket, quote, etc.
** "closer" is whatever closes the sub-syntax area.  For example, a right parenthesis, bracket, quote, etc.
** "escaper" is the character used to escape within the sub-syntax area.  If put before an instance of the closer, that instance of the closer will not be perceived as the closer.  Similarly, the escaper can escape itself.
** "syntax" is a sub-syntax specification.  This may be a whole other syntax specification object or may even point to the same syntax specification, for a recursive grammar.  For example, a left and right parenthesis enclosure may point to itself as one of its own constituent enclosures... enabling, infinite recursive logical or mathematical evaluations, for example.
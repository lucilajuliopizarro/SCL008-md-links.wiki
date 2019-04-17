1.-Extracion de link readme
2.-Instalación npm install --save markdown-link-extractor
3.-ingresas ejemplos:
"use strict";

var fs = require('fs');
var markdownLinkExtractor = require('markdown-link-extractor');

var markdown = fs.readFileSync('README.md').toString();

var links = markdownLinkExtractor(markdown);

links.forEach(function (link) {
    console.log(link);
});
4.-Practicar
5.-Estudiar Curso Javascript - Funciones callback 
6.-Estudiar Curso Javascript - Funciones Promesas 
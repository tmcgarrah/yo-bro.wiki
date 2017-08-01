'use strict';

var wordList = ['strength', 'afterwards', 'background', 'photograph', 'successful', 'understand'];

function wantedWords(list, vowels, cons, notIn) {

  let newList = [];
  let listVowels = ['a', 'e', 'i', 'o', 'u'];
  let vowelCount = 0;
  let consCount = 0;

  for (var i = 0; i < list.length; i++) {
    for (var j = 0; j < list[j].length; j++) {
      if (list[i].charAt(j) === )
    }
  }
}

console.log(wantedWords(wordList, 1, 7, ['m', 'y']));     // ['strength']
console.log(wantedWords(wordList, 3, 7, ['m', 'y']));     // ['afterwards', 'background', 'photograph', 'successful', 'understand']
console.log(wantedWords(wordList, 3, 7, ['a', 's' , 'm', 'y']));    // []
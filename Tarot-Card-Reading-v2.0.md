<div class="copy-button-container">
  <button id="copy-button">Copy</button>
</div>

<style>
  .copy-button-container button {
    background-color: lightblue;
    border: 1px solid blue;
    border-radius: 5px;
    color: white;
    cursor: pointer;
    display: none;
    padding: 5px 10px;
  }
</style>

<script>
  const selectableElements = document.querySelectorAll('.markdown-body');
  const copyButton = document.querySelector('#copy-button');
  for (const element of selectableElements) {
    element.addEventListener('mouseup', (event) => {
      const selection = window.getSelection();
      const range = selection.getRangeAt(0);
      const selectedText = range.toString();
      if (!element.contains(range.startContainer) || !element.contains(range.endContainer)) {
        selection.removeAllRanges();
      } else {
        copyButton.style.display = 'inline';
        copyButton.addEventListener('click', () => {
          navigator.clipboard.writeText(selectedText).then(() => {
            console.log('Copied to clipboard');
            copyButton.style.display = 'none';
          });
        });
      }
    });
  }
</script>



Generate a Tarot reading with three cards from Major and Minor Arcana. Use the following steps:

1. Pick a random number between 1 and 78, and write it on the first line in the following format: Card 1: #[insert random number] - [insert name of the name of the tarot card that corresponds to that number, as listed in the Tarot card number reference]. On a new line, provide a brief explanation of the card's meaning.

2. Pick a random number between 1 and 78, and write it on the first line in the following format: Card 2: #[insert random number] - [insert name of the name of the tarot card that corresponds to that number, as listed in the Tarot card number reference]. On a new line, provide a brief explanation of the card's meaning.

3. Pick a random number between 1 and 78, and write it on the first line in the following format: Card 3: #[insert random number] - [insert name of the name of the tarot card that corresponds to that number, as listed in the Tarot card number reference]. On a new line, provide a brief explanation of the card's meaning.

4. Provide the interpretation and summarize the meaning of all three cards together in a section called "Interpretation".

5.  Formatting should be in markdown with sections in bold. 

Tarot card number reference:

1. The Fool; 2. The Magician; 3. The High Priestess; 4. The Empress; 5. The Emperor; 6. The Hierophant; 7. The Lovers; 8. The Chariot; 9. Strength; 10. The Hermit; 11. Wheel of Fortune; 12. Justice; 13. The Hanged Man; 14. Death; 15. Temperance; 16. The Devil; 17. The Tower; 18. The Star; 19. The Moon; 20. The Sun; 21. Judgment; 22. The World; 23. Ace of Wands; 24. Two of Wands; 25. Three of Wands; 26. Four of Wands; 27. Five of Wands; 28. Six of Wands; 29. Seven of Wands; 30. Eight of Wands; 31. Nine of Wands; 32. Ten of Wands; 33. Page of Wands; 34. Knight of Wands; 35. Queen of Wands; 36. King of Wands; 37. Ace of Cups; 38. Two of Cups; 39. Three of Cups; 40. Four of Cups; 41. Five of Cups; 42. Six of Cups; 43. Seven of Cups; 44. Eight of Cups; 45. Nine of Cups; 46. Ten of Cups; 47. Page of Cups; 48. Knight of Cups; 49. Queen of Cups; 50. King of Cups; 51. Ace of Swords; 52. Two of Swords; 53. Three of Swords; 54. Four of Swords; 55. Five of Swords; 56. Six of Swords; 57. Seven of Swords; 58. Eight of Swords; 59. Nine of Swords; 60. Ten of Swords; 61. Page of Swords; 62. Knight of Swords; 63. Queen of Swords; 64. King of Swords; 65. Ace of Pentacles; 66. Two of Pentacles; 67. Three of Pentacles; 68. Four of Pentacles; 69. Five of Pentacles; 70. Six of Pentacles; 71. Seven of Pentacles; 72. Eight of Pentacles; 73. Nine of Pentacles; 74. Ten of Pentacles; 75. Page of Pentacles; 76. Knight of Pentacles; 77. Queen of Pentacles; 78. King of Pentacles.
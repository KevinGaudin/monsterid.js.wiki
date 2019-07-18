<h3 align="center">
How to add MonsterID.js to your site
</h3>

1. [Download and add `monsterid.min.js`][build] to your site.

[build]: https://raw.githubusercontent.com/KevinGaudin/monsterid.js/master/build/monsterid.min.js

2. In the `<head>`, add:
   ```html
   <script type="text/javascript" src="monsterid.min.js"></script>
   ```

3. Now where ever you want to add a MonsterID, simply add:
   ```html
   <img id="thisMonster" class="avatar" />
   ```
   (It is recommended to have an `id` because you will need to select that element later.)

5. Now somewhere in your javascript, just add:
   ```javascript
   MonsterId.getAvatar("text", document.getElementById('thisMonster'));
   ```

6. You can also create one with the JS DOM instead:
   ```javascript
   var monster = document.createElement('img');
   monster.className = "avatar";
   document.body.appendChild(monster);
   MonsterId.getAvatar("text", monster);
   ```
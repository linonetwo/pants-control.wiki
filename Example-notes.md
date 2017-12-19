## Load Cards
```js
const cards = [];
const noteRootPath = path.join(getPath('appData'), 'PantsControl', 'notes');
await fs.ensureDir(noteRootPath);
const noteDirNames = await fs.readdir(noteRootPath);
for (let noteID of noteDirNames) {
try {
const cardJSON = await fs.readJson(path.join(noteRootPath, noteID, `${noteID}.json`));
cards.push(cardJSON);
} catch (error) {
console.error(`${noteID} doesn't exist?`);
}
}
return cards;
```

## Save Cards
```js
const { card, id } = req.body;
const notePath = path.join(getPath('appData'), 'PantsControl', 'notes', id, `${id}.json`);
fs.outputJson(notePath, card);
```

## Get Config

```js
console.log(JSON.stringify({
noteLoader: {
noteLoaderID: 'fc68bbba-450f-4c85-9584-f9509228628b',
criticalNotes: ['fc68bbba-450f-4c85-9584-f9509228628b'],
},
noteSaver: {
noteSaverID: 'a5432445-a001-452d-b26c-ef5f3d4bbd63',
},
}, null, ' '))
```
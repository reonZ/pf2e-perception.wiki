# Blind-Fight
Add the following 3 `RollOption` to the feat
```json
{"key":"RollOption","domain":"all","option":"self:pf2perception:visibility:noff-self:all"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:concealed:dc:0"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:hidden:dc:5"}
```

# Faerie Fire
Create an effect and add the following 4 `RollOption` to it
```json
{"key":"RollOption","domain":"all","option":"self:pf2perception:visibility:seeinvis:all"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:visibility:seeinvis-self:all"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:visibility:reduce:concealed"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:visibility:reduce-self:concealed"}
```

# Methodical Debilitations
Create an effect for the second part of the feat and add the following 4 `RollOption` to it
```json
{"key":"RollOption","domain":"all","option":"self:pf2perception:lesser:ac-self:0"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:standard:ac-self:0"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:greater:ac-self:2"}
{"key":"RollOption","domain":"all","option":"self:pf2perception:greater-prone:ac-self:2"}
```

# Mounted Combat
create a script macro with the following content
```js
const uuid = 'Compendium.pf2e.other-effects.Item.9c93NfZpENofiGUp'
const mountee = canvas.tokens.controlled[0]?.actor
const mount = game.user.targets.first()

if (!mountee || !mount) {
    ui.notifications.error('You must select a token and target its mount.')
}

const exist = mountee.itemTypes.effect.find(i => i.sourceId === uuid)
if (exist) {
    exist.delete()
    return
}

const source = (await fromUuid(uuid)).toObject()
const rule = {
    key: 'RollOption',
    domain: 'all',
    option: `self:pf2perception:cover:ignore:${mount.id}`,
}

source.name += ` (${mount.name})`
source.system.rules.push(rule)
mountee.createEmbeddedDocuments('Item', [source])
``` 
select a token and target its mount then click on the macro, it will automatically add the `Effect: Mounted` to the selected token actor while adding the module's rollOption which will ignore the mount from giving cover from and to the mounted actor.
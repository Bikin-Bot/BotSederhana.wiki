oke ini hanya materi singkat aja. disini saya akan memberikan alternatif penulisan kode.

### Semuanya di doPost
```javascript
function doPost(e){
  bot.handleUpdate(e)
  bot.command('start',(res)=>{
    bot.reply("hai")
 })
}
```
### Fungsi handle pesan dari bot ditaruh di function/file script terpisah
```javascript
function doPost(e){
  bot.handleUpdate(e)
  return handleMessage()
}

function handleMessage(){
bot.command('start',(res)=>{
    bot.reply("hai")
 })
}
```
### Fungsi handle pesan dari bot ditaruh di function/file script terpisah dengan if else (versi 15 keatas)
```javascript
function doPost(e){
  let update = bot.handleUpdate(e) //boolean <true|false>
  if(update){
    return handleMessage()
  }
}

function handleMessage(){
bot.command('start',(res)=>{
    bot.reply("hai")
 })
}
```
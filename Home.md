const Discord = require('discord.js')
const client = new Discord.Client()
const prefix = "seu prefix aqui"
client.on("ready", () => {
  console.log(`Em funcionamento!!!! total de ${client.channels.size} Canais, em ${client.guilds.size} servers, um total de ${client.users.size} usuarios.`)
})
 
 
client.login("seu token aqui")
 
 
client.on("message", (message) => {
  if (message.author.bot) return;
  if (message.channel.type !== 'text') return;
  if (!message.content.startsWith("seu preifx aqui")) return
 
  if (message.content.startsWith("seu prefix aqui" + "ping")) {
    message.channel.sendMessage("Pong!")
  }
})
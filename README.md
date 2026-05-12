import discord
from discord.ext import commands

atıklar = {
    "kağıt": ["gazete", "dergi", "koli", "defter", "karton"],
    "plastik": ["su şişesi", "yoğurt kabı", "naylon poşet", "şampuan şişesi"],
    "cam": ["kavanoz", "soda şişesi", "parfüm şişesi"],
    "metal": ["konserve kutusu", "içecek kutusu", "alüminyum folyo"],
    "pil": ["kalem pil", "batarya", "saat pili"]
}

# Bot ayarları
intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix='!', intents=intents)

# Atık veri tabanı
geri_donusum_rehberi = {
    "kağıt": "Mavi geri dönüşüm kutusuna atmalısın.",
    "plastik": "Sarı geri dönüşüm kutusuna atmalısın.",
    "cam": "Yeşil/Beyaz cam kumbarasına atmalısın.",
    "metal": "Gri geri dönüşüm kutusuna atmalısın.",
    "pil": "Atık pil toplama noktalarına bırakmalısın.",
    "organik": "Kompost yapabilir veya çöp kutusuna atabilirsin."
}

# Malzeme eşleştirme sözlüğü
malzemeler = {
    "gazete": "kağıt", "dergi": "kağıt", "koli": "kağıt",
    "pet şişe": "plastik", "poşet": "plastik",
    "kavanoz": "cam", "şişe": "cam",
    "konserve": "metal", "kola kutusu": "metal",
    "batarya": "pil", "akü": "pil"
}

@bot.event
async def on_ready():
    print(f'{bot.user} olarak giriş yapıldı! Dünyayı kurtarmaya hazırız! 🌍')

@bot.command()
async def atik(ctx, *, esya: str):
    esya = esya.lower() # Küçük harfe çevirerek hata payını azaltıyoruz
    
    if esya in malzemeler:
        kategori = malzemeler[esya]
        tavsiye = geri_donusum_rehberi[kategori]
        await ctx.send(f"**{esya.capitalize()}** bir **{kategori}** atığıdır. {tavsiye}")
    else:
        await ctx.send("Üzgünüm, bu eşyayı listemde bulamadım. Ama genel bir kural: Temizse geri dönüştürülebilir! ✨")

@bot.command()
async def liste(ctx):
    mesaj = "**Hangi malzemeleri biliyorum?**\n" + ", ".join(malzemeler.keys())
    await ctx.send(mesaj)


bot.run("TOKEN HERE")

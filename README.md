# Sesten Sese Çeviri (Speech-to-Speech) Demo Uygulaması

Bu repository, **kaskad mimari** kullanan bir  
**sesten sese çeviri (speech-to-speech translation)** sisteminin  
**yalnızca demo amaçlı** uygulamasını içermektedir.

Sistem aşağıdaki adımlardan oluşmaktadır:

**Ses → Metin (ASR) → Çeviri (MT) → Ses (TTS)**

Bu repoda **sadece demo notebook’u** bulunmaktadır.  
Eğitilmiş modeller, boyut kısıtları nedeniyle GitHub’da yer almamakta olup  
**Google Drive üzerinden yüklenmektedir**.

---

## 🚀 Google Colab Üzerinden Çalıştırma

Uygulama, herhangi bir yerel kurulum gerektirmeden  
**Google Colab** üzerinden çalıştırılabilir.

### 1️⃣ Demo Notebook’unu Açma

- `SestenSeseColabUygulama.ipynb` dosyasını Google Colab’da açın  

🧠 Kullanılan Modeller

Bu demo uygulaması, kaskad mimari (cascaded architecture) temel alınarak
geliştirilmiştir. Sistem; ASR, MT ve TTS olmak üzere üç ana bileşenden
oluşmakta olup, her bir bileşen ayrı ayrı eğitilmiş ve demo aşamasında
ardışık biçimde birlikte kullanılmıştır.

🔹 ASR – Automatic Speech Recognition (Konuşma Tanıma)

Konuşma sinyalini metne dönüştürmek amacıyla kullanılmıştır

Eğitimi tarafımdan gerçekleştirilen, ince ayarlı (fine-tuned) bir
konuşma tanıma modeli kullanılmaktadır

Model, gürültüye dayanıklılık ve konuşma doğruluğunu artırmak amacıyla
özelleştirilmiştir

Demo sırasında giriş sesinin metin çıktısı bu model üzerinden üretilmektedir

🔹 MT – Machine Translation (Makine Çevirisi)

ASR bileşeninden elde edilen metni hedef dile çevirmek için kullanılmıştır

Eğitimi tarafımdan gerçekleştirilen bir
sinirsel makine çeviri (Neural Machine Translation) modeli kullanılmaktadır

Model, konuşma diline özgü cümle yapıları göz önünde bulundurularak
eğitilmiş ve optimize edilmiştir

🔹 TTS – Text-to-Speech (Metinden Konuşmaya)

Çevrilen metni tekrar konuşma sinyaline dönüştürmek amacıyla kullanılmıştır

Bu çalışmada SpeechT5 tabanlı bir metinden konuşmaya modeli kullanılmaktadır

SpeechT5 modeli, çok görevli (multi-task) yapısı sayesinde
metin–ses dönüşümlerinde yüksek kalite sağlamaktadır

Demo çıktısı olan nihai ses dosyası bu bileşen üzerinden üretilmektedir

Bu modüler yapı sayesinde her bir bileşen bağımsız olarak geliştirilebilir,
farklı modellerle değiştirilebilir ve sistem kolaylıkla genişletilebilir.

## 1. Redis Nedir ve Genel Anlamda Ne İşe Yarar?

**Redis**, verileri disk yerine doğrudan **RAM (bellek)** üzerinde tutan, çok hızlı bir **anahtar-değer (key-value) veri deposu ve önbellek (cache) sistemidir**. Veriler bellekten okunduğu için yanıt süreleri milisaniye hatta mikrosaniye düzeyindedir.

### Temel Kullanım Alanları
* **Önbellekleme (Caching):** Sık sorgulanan veritabanı sonuçlarını veya sayfa içeriklerini bellekte saklayarak ana veritabanının yükünü azaltır ve uygulamayı hızlandırır.
* **Oturum (Session) Yönetimi:** Kullanıcı giriş bilgilerini ve sepet/oturum durumlarını hızlı ve merkezi şekilde tutar.
* **Sıralamalar ve Sayaçlar:** Anlık beğeni/görüntülenme sayaçları, hız sınırlama (rate limiting) ve skor tabloları (`sorted set`) için çok uygundur.
* **Kuyruk ve Mesajlaşma:** Arka plan iş kuyrukları veya yayınla-abone ol (`Pub/Sub`) yapılarıyla servisler arası anlık veri akışı sağlar.

---

## 2. Redis Komut Satırı Programı: `redis-cli`

Redis ile bağlantı kurmanızı sağlayan standart komut satırı programı **`redis-cli`**'dir (*Redis Command Line Interface*). Redis kurulumuyla birlikte gelir ve terminal üzerinden Redis sunucusuna bağlanıp komut göndermenize, verileri incelemenize ve sunucu durumunu izlemenize olanak tanır.

### Temel Bağlantı Kullanımları
* **Yerel sunucuya bağlanma (varsayılan host `127.0.0.1` ve port `6379`):**
  ```bash
  redis-cli
  ```

- **Uzak sunucuya veya farklı porta bağlanma:**
    
    Bash
    
    ```
    redis-cli -h <sunucu-adresi> -p <port-numarasi>
    ```
    
- **Parola (ACL veya `requirepass`) ile bağlanma:**
    
    Bash
    
    ```
    redis-cli -h <sunucu-adresi> -p <port-numarasi> -a <parola>
    ```
    
    > **Güvenlik Notu:** Komut geçmişinde parolanın görünmemesi için bağlantı kurduktan sonra etkileşimli ortamda `AUTH <parola>` komutunu kullanmak daha güvenlidir.
    
- **Tek bir komut çalıştırıp çıkma:**
    
    Bash
    
    ```
    redis-cli ping
    ```
    
    _(Sunucu çalışıyorsa `PONG` yanıtını döndürür.)_
    

## 3. Terminal Bağlantı Senaryosu ve Hata Analizi

### Uygulanan Komutlar ve Alınan Çıktılar

Bash

```
enver@pardus:~$ redis-cli
Could not connect to Redis at 127.0.0.1:6379: Connection refused
not connected> 
enver@pardus:~$ redis-cli -h 10.64.1.2 -p 6397
Could not connect to Redis at 10.64.1.2:6397: Connection refused
not connected> 
enver@pardus:~$ redis-cli -h 10.64.1.2 -p 6379
10.64.1.2:6379> 
enver@pardus:~$ redis-cli ping
Could not connect to Redis at 127.0.0.1:6379: Connection refused
enver@pardus:~$ redis-cli -h 10.64.1.2 -p 6379 -ping
Unrecognized option or bad number of args for: '-ping'
enver@pardus:~$ 
```

### Çıktıların Detaylı Analizi

1. **`127.0.0.1:6379` (`Connection refused`):** Kendi Pardus bilgisayarınızda yerel Redis servisi çalışmıyor veya kurulu değil. Parametresiz yazılan `redis-cli` ve `redis-cli ping` komutları varsayılan olarak yerel makineye (`127.0.0.1:6379`) bağlanmaya çalıştığı için reddedilmiştir.
    
2. **`10.64.1.2:6397` (`Connection refused`):** Port numarasını `6379` yerine yanlışlıkla `6397` olarak yazıldığı için bağlantı reddedilmiştir.
    
3. **`10.64.1.2:6379>`:** Bu istem satırı **uzak sunucuya bağlantının başarılı olduğunu** gösterir; etkileşimli Redis komut satırına giriş yapılmıştır.
    
4. **`redis-cli -h 10.64.1.2 -p 6379 -ping`:** Tek tireli `-ping` geçerli bir seçenek/parametre değildir; komut tire olmadan `ping` şeklinde yazılmalıdır.
    

### Doğru Kullanım Adımları

1. **Uzak Sunucuya Etkileşimli Bağlanma:**
    
    Bash
    
    ```
    redis-cli -h 10.64.1.2 -p 6379
    ```
    
    - **Doğrulama:** İstem (`10.64.1.2:6379>`) açıldığında `ping` yazıp Enter'a basın; ekranda `PONG` yanıtını görürseniz bağlantı ve sunucu sağlıklı çalışıyor demektir.
        
2. **Tek Komutta Bağlantıyı Test Etme (Etkileşimli Moda Girmeden):**
    
    Bash
    
    ```
    redis-cli -h 10.64.1.2 -p 6379 ping
    ```
    
    - **Doğrulama:** Komut çıktısı olarak `PONG` döner ve doğrudan Pardus kabuk istemine (`enver@pardus:~$`) geri dönersiniz.
        
3. **Yerel Redis Servisini Kontrol Etme (Pardus Üzerinde):** Kendi Pardus makinenizde (`127.0.0.1`) de Redis çalıştırmak istiyorsanız servis durumunu kontrol edin:
    
    Bash
    
    ```
    systemctl status redis-server
    ```
    
    - **Doğrulama:** Servis çalışıyorsa `active (running)` görünür. Yüklü değil veya kapalıysa `sudo apt install redis-server` ya da `sudo systemctl start redis-server` komutlarıyla kurup başlatabilirsiniz.
        

## 4. Temel Redis Komutları ve Kullanımları

### Genel Etkileşimli Komutlar

- `PING` — Sunucunun yanıt verip vermediğini kontrol eder (`PONG` döner).
    
- `SET anahtar deger` — Bir anahtar-değer çifti kaydeder.
    
- `GET anahtar` — Kaydedilen değeri okur.
    
- `INFO` — Bellek kullanımı, istemci sayısı ve sürüm gibi sunucu bilgilerini gösterir.
    
- `MONITOR` — Sunucuya gelen tüm komutları gerçek zamanlı olarak izler.
    

### Sunucu Bilgisi ve İstatistikleri: `INFO`

Sunucu hakkında detaylı bilgi ve istatistikleri döndüren komuttur.

  

- **Tüm sunucu bilgisi ve istatistiklerini alma:**
    
    Plaintext
    
    ```
    INFO
    ```
    
- **Belirli bölümleri filtreleyerek alma:**
    
    - `INFO server` — Redis sürümü, çalışma süresi (`uptime_in_days`), port ve işletim sistemi bilgileri.
        
    - `INFO memory` — Kullanılan bellek (`used_memory_human`), tepe bellek ve bellek politikaları.
        
    - `INFO clients` — Bağlı istemci sayısı (`connected_clients`) ve engellenen istemciler.
        
    - `INFO stats` — Toplam işlenen komut sayısı (`total_commands_processed`), anlık saniye başına işlem (`instantaneous_ops_per_sec`) ve hit/miss istatistikleri.
        
    - `INFO keyspace` — Veritabanlarındaki anahtar sayıları ve süresi dolacak anahtarlar.
        
- **Terminalden tek komutta çalıştırma:**
    
    Bash
    
    ```
    redis-cli -h 10.64.1.2 -p 6379 INFO memory
    ```
    
- **Canlı özet istatistik görünümü:**
    
    Bash
    
    ```
    redis-cli -h 10.64.1.2 -p 6379 --stat
    ```
    

### Tüm Anahtarları (Keys) Listeleme: `KEYS` ve `SCAN`

Veritabanındaki tüm anahtarları döndürmek için **`KEYS *`** komutu kullanılır.

  

- **Tüm anahtarları getirme:**
    
    Plaintext
    
    ```
    KEYS *
    ```
    
- **Joker karakterlerle desen filtreleme:**
    
    - `KEYS kullanici:*` — `kullanici:` ile başlayan tüm anahtarları döndürür.
        
    - `KEYS oturum_?` — Tek karakter farkıyla `oturum_` desenine uyan anahtarları döndürür.
        

> **Üretim (Production) Ortamı Uyarısı:** `KEYS` komutu veritabanındaki tüm anahtarları tek seferde tarar. Anahtar sayısı çok fazlaysa sunucuyu geçici olarak bloklayabilir. Büyük veri setlerinde bunun yerine aşamalı tarama yapan **`SCAN`** komutunu kullanmak daha güvenlidir:
> 
>   
> 
> Plaintext
> 
> ```
> SCAN 0 COUNT 100
> ```

### Anahtarın (Key) Değerini Okuma: `GET`

Bir anahtarın sakladığı değeri döndüren temel komuttur.

Plaintext

```
GET anahtar_adi
```

#### `GET` Komutunun Özellikleri ve Döndürdüğü Bilgi

- **Ne bilgi verir?** Yalnızca belirttiğiniz anahtara karşılık gelen **kaydedilmiş değeri** döndürür (örneğin bir kullanıcı adı, token, JSON metni veya sayı).
    
- **Varlık durumu:** Anahtar mevcutsa ve değeri bir dize (`string`) ise değerini döndürür; anahtar mevcut değilse **`nil`** döndürür.
    
- **Veri tipi kısıtı:** Yalnızca `string` tipindeki değerlerde çalışır. Anahtar farklı bir veri tipindeyse (`hash`, `list`, `set`, `zset`) **`WRONGTYPE`** hatası verir; bu durumda tipine uygun komut (`HGETALL`, `LRANGE`, `SMEMBERS` vb.) kullanılmalıdır.
    
- **Metaveri vermez:** Anahtarın ne zaman oluşturulduğunu, ne kadar bellek kapladığını veya kalan yaşam süresini (`TTL`) göstermez:
    
    - Kalan yaşam süresi için: `TTL anahtar_adi`
        
    - Anahtarın veri tipini öğrenmek için: `TYPE anahtar_adi`
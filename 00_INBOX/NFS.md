Bu rehber, uzak bir sunucudaki NFS paylaşımlarını listeleme, Pardus üzerinde karşılaşılan `PATH` erişim sorunlarını çözme ve paylaşımları yerel sisteme bağlama adımlarını içerir.

## 1. Uzak Sunucudaki NFS Paylaşımlarını Görüntüleme

Uzak bir sunucunun dışa aktardığı (paylaştığı) dizinleri ve erişim izni verilen istemcileri listelemek için **`showmount`** komutu kullanılır.

### Temel Kullanım

```
showmount -e <sunucu_ip_veya_alan_adi>
```

**Örnek:**

```
showmount -e 10.64.1.2
```

### Teknik Detaylar ve Gereksinimler

- **`-e` (`--exports`) Parametresi:** Hedef sunucudaki paylaşılan dizinleri ve erişim yetkisi olan IP/alt ağ bilgilerini listeler.
    
- **Gerekli Paket:** İstemci makinede bu aracın çalışması için Debian/Pardus/Ubuntu sistemlerde `nfs-common`, RHEL/CentOS/Fedora sistemlerde ise `nfs-utils` paketinin kurulu olması gerekir.
    
- **NFSv4 ve Güvenlik Duvarı Kısıtlamaları:** `showmount`, arka planda `rpcbind` (TCP/UDP 111) ve `mountd` servislerini sorgular. Sunucuda yalnızca NFSv4 (TCP 2049) açıksa ve RPC portları güvenlik duvarıyla engellenmişse komut zaman aşımına uğrar. Bu durumda paylaşımları görmek için sunucunun kök NFS dizini geçici olarak bağlanabilir:
    
    ```
    sudo mount -t nfs4 10.64.1.2:/ /mnt && ls /mnt
    ```
    

## 2. Pardus'ta `showmount: komut bulunamadı` Hatası ve Çözümü

Pardus (ve Debian tabanlı sistemler) güvenlik ve düzen gereği standart kullanıcıların `PATH` ortam değişkenine `/sbin` ve `/usr/sbin` dizinlerini varsayılan olarak eklemez. `showmount` komutu sistemde kurulu olsa dahi bu dizinlerde yer aldığı için standart kullanıcı terminali komutu bulamaz.

### Çözüm Yöntemleri

1. **Tam Yol Belirterek Çalıştırma (`sudo` gerekmez):**
    
    ```
    /sbin/showmount -e 10.64.1.2
    ```
    
    _Doğrulama:_ Komut hata vermeden `Export list for 10.64.1.2:` başlığı altında paylaşılan dizinleri listeler.
    
2. **`sudo` Kullanarak Çalıştırma:**
    
    ```
    sudo showmount -e 10.64.1.2
    ```
    
3. **Kalıcı `PATH` Düzenlemesi (İsteğe bağlı):** Kullanıcı profilinize ilgili dizinleri ekleyerek komutu doğrudan kullanabilirsiniz:
    
    ```
    echo 'export PATH=$PATH:/usr/sbin:/sbin' >> ~/.bashrc && source ~/.bashrc
    ```
    
    _Doğrulama:_ `which showmount` komutu çalıştırıldığında `/usr/sbin/showmount` veya `/sbin/showmount` çıktısı alınır.
    

## 3. NFS Paylaşımlarını Sisteme Bağlama (Mount)

Uzak NFS dizinlerini yerel dosya sistemine dahil etmek için **`mount`** komutu kullanılır.

### Geçici Bağlama Adımları

`mount` komutuyla yapılan bağlantılar sistem yeniden başlatıldığında sıfırlanır.

1. **Yerel bağlama noktası (hedef klasör) oluşturun:**
    
    ```
    sudo mkdir -p /mnt/nfs_paylasim
    ```
    
2. **Uzak paylaşımı yerel klasöre bağlayın:**
    
    ```
    sudo mount -t nfs 10.64.1.2:/paylasim_adi /mnt/nfs_paylasim
    ```
    
    _(Not: `/paylasim_adi` kısmını `showmount -e` çıktısında gördüğünüz gerçek dizin yolu ile değiştirin.)_
    
3. **Bağlantıyı doğrulayın:**
    
    ```
    df -hT | grep nfs
    ```
    
    _Doğrulama:_ Çıktıda uzak sunucu adresi, dosya sistemi türü (`nfs` veya `nfs4`), disk kapasitesi ve `/mnt/nfs_paylasim` hedef yolu listelenir.
    

### Ek Seçenekler ve Yönetim Komutları

- **Salt Okunur / Okuma-Yazma Modu (`-o`):**
    
    ```
    # Sadece okuma (Read-Only)
    sudo mount -t nfs -o ro 10.64.1.2:/paylasim_adi /mnt/nfs_paylasim
    
    # Okuma ve yazma (Read-Write - sunucu izni gerektirir)
    sudo mount -t nfs -o rw 10.64.1.2:/paylasim_adi /mnt/nfs_paylasim
    ```
    
- **NFSv4 Protokolünü Zorlama:**
    
    ```
    sudo mount -t nfs4 10.64.1.2:/paylasim_adi /mnt/nfs_paylasim
    ```
    
- **Bağlantıyı Kesme (`umount`):**
    
    ```
    sudo umount /mnt/nfs_paylasim
    ```
    

### Kalıcı Bağlama (`/etc/fstab` Yapılandırması)

Sistem her yeniden başlatıldığında NFS paylaşımının otomatik olarak bağlanması için `/etc/fstab` dosyasına aşağıdaki satır eklenir (`_netdev` seçeneği, ağ arayüzü hazır olmadan bağlama işleminin denenmesini önler):

```
10.64.1.2:/paylasim_adi  /mnt/nfs_paylasim  nfs  defaults,_netdev  0  0
```
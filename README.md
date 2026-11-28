 EchoBattery

Windows için C# ve .NET 8 ile geliştirilmiş WPF pil izleme ve güç yönetimi uygulaması.

**GitHub açıklaması:** Gerçek zamanlı pil izleme ve Eko Modu güç yönetimi sunan, .NET 8 WPF tabanlı Windows uygulaması.

## Özellikler

- Pil yüzdesi, şarj durumu, tahmini kalan süre ve donanım bildiriyorsa anlık şarj/tüketim hızı.
- Pil verilerini 3 saniyede bir yenileme.
- Bildirim alanı simgesi ve kompakt pil paneli.
- Türkçe ve İngilizce arayüz.
- Eko Modu: Windows Güç Tasarrufu planını etkinleştirmeyi, işlemci üst sınırını `%50` ve alt sınırını `%5` yapmayı, işlemci boost'unu kapatmayı ve desteklenen ekran parlaklığını `%25` seviyesine indirmeyi dener.
- Ekran destekliyorsa Eko Modu sırasında `60 Hz` kullanmayı dener. Mod kapatılırken güç planını Dengeli'ye alır, işlemci ayarlarını geri çeker ve uygulamanın kaydettiği parlaklık/yenileme değerlerini geri yüklemeyi dener.

Donanıma veya sürücüye bağlı olarak parlaklık, yenileme hızı ve WMI pil verilerinin bazıları desteklenmeyebilir. Uygulama bu durumları arayüzde bildirir.

## Teknolojiler

- C# / .NET 8
- WPF ve XAML
- `System.Management` ile WMI
- Bildirim alanı simgesi için Windows Forms `NotifyIcon`

### Kaynak kodu dil dağılımı

Yaklaşık oranlar, `bin`/`obj` çıktıları ve görsel varlıklar hariç tutularak C#, XAML ve proje dosyasının kaynak baytları üzerinden hesaplanmıştır:

| Dil | Yaklaşık oran |
|---|---:|
| C# | %52,6 |
| XAML | %46,7 |
| XML / MSBuild proje yapılandırması | %0,7 |

GitHub, XAML dosyalarını Linguist kurallarına göre farklı sınıflandırabilir; bu nedenle GitHub'daki dil çubuğu bu yaklaşık oranlardan farklı görünebilir.

## Gereksinimler

- Windows
- Geliştirme ve derleme için .NET 8 SDK

## Çalıştırma

Proje klasöründe PowerShell açıp:

```powershell
dotnet run --project .\EchoBattery.csproj
```

## Yayınlama

64 bit Windows için kendi .NET çalışma zamanını içeren Release çıktısı oluşturmak için:

```powershell
dotnet publish .\EchoBattery.csproj -c Release -r win-x64 --self-contained true
```

Çıktı `bin\Release\net8.0-windows\win-x64\publish\` klasöründe oluşur. Uygulamayı dağıtırken bu klasörün tamamını kopyalayın; tepsi simgesi `Assets\EchoBatteryTray.ico` dosyasına ihtiyaç duyar.

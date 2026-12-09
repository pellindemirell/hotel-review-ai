# Hotel Review AI

[English](README.md) · **Türkçe**

Otel misafir yorumlarını doğru ekibe giden işlere dönüştüren bir platform. Her yorumu okur, misafirin neden bahsettiğini bulur (oda, yemek, personel, temizlik ve dahası), her bölümün duygusunu puanlar ve sorunları sorumlu departmana aksiyon maddesi olarak yönlendirir.

2026 yazında bir yazılım geliştirme stajında, staj ekibi tarafından geliştirildi.

## Özellikler

- **Yorum aktarımı.** Yorumlar tek tek ya da CSV ve Excel dosyalarından toplu olarak eklenir.
- **Konu bazlı duygu analizi (ABSA).** Her yorum cümleciklere ayrılır; her cümleciğe bir konu, bir kategori ve bir duygu atanır.
- **Departman yönlendirme.** Olumsuz bulgular, önem ve aciliyet derecesiyle birlikte ilgili departmana aksiyon maddesi olarak düşer.
- **LLM analizi.** Anahtar tanımlıysa, yorumların bir LLM (Google Gemini) ile daha derin analizi ve RAG tabanlı bir sohbet asistanı.
- **Gösterge paneli.** Otel bazında kategori ve departman istatistikleri; tek kurulumda birden fazla otel.
- **Hesaplar ve roller.** JWT ile giriş, BCrypt ile saklanan parolalar; otel ve departman bazında personel ve kullanıcılar.
- **Arka planda analiz.** Analiz kuyruğunu bir arka plan işçisi işler, böylece aktarımlar hızlı döner.

## Mimari

```text
İstemci ──HTTP──► HotelReviewAI.Api (ASP.NET Core, port 5012)
                    │  MediatR komut ve sorguları (Application)
                    │  EF Core + PostgreSQL (Persistence)
                    └──HTTP──► ai-service (Python FastAPI, port 8000)
                                  ABSA, kategoriler, departman yönlendirme, LLM
                                  └──► PostgreSQL
```

| Bölüm | Teknoloji |
| --- | --- |
| API | C#, ASP.NET Core (.NET 10), Clean Architecture (`Api`, `Application`, `Domain`, `Infrastructure`, `Persistence`, `Shared`), MediatR (CQRS), FluentValidation, Mapster, Serilog, Scalar ile OpenAPI |
| Veri | Entity Framework Core migration'ları, PostgreSQL 16 (Npgsql) |
| Yapay zekâ servisi | Python, FastAPI, PyTorch, scikit-learn, spaCy, SQLAlchemy, Google Gemini |
| Testler | xUnit, FluentAssertions, NSubstitute (API); pytest (yapay zekâ servisi); Postman koleksiyonu |
| Çalıştırma | Docker Compose: PostgreSQL, yapay zekâ servisi ve API |
| CI | GitHub Actions: .NET çözümünü geri yükler ve derler |

## Çalıştırma

1. `docker-compose.yml` dosyasının yanına bir `.env` dosyası oluştur ve kendi değerlerini yaz:

   ```bash
   DB_PASSWORD=degistir
   JWT_SECRET=en-az-32-karakterlik-uzun-ve-rastgele-bir-anahtar
   ```

   `.env` dosyasını Git'e ekleme; `.gitignore` zaten dışarıda tutuyor. Compose dosyasındaki varsayılanlar yalnızca geliştirme içindir; kendi bilgisayarın dışında kullanma.

2. Hepsini başlat:

   ```bash
   docker compose up --build
   ```

3. API belgeleri: <http://localhost:5012/scalar/v1>, yapay zekâ servisi: <http://localhost:8000/docs>.

İsteğe bağlı yapay zekâ servisi ayarları: `GEMINI_API_KEY` LLM analizini açar, `AI_SERVICE_API_KEY` yapay zekâ servisinin yazma uçlarını korur.

## Testler

```bash
dotnet test src/HotelReviewAI.Tests
```

```bash
cd ai-service
pip install -r requirements.txt -r requirements-dev.txt
pytest
```

## Veri ve gizlilik

Aktarılan yorumlar, yazan kişilerin adlarını içerebilir. Bu veriyi kendi veritabanında tut, Git'e ekleme.

## Ekip

Staj ekibi tarafından geliştirildi. Bakımını Pelin Demirel yapıyor · [GitHub](https://github.com/pellindemirell)

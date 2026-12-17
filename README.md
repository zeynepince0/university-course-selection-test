# 🎓 University Course Selection System & Automated Testing

Bu proje, Spring Boot kullanılarak geliştirilmiş bir Üniversite Ders Seçimi ve Danışman Onay Sistemi'dir. Projenin temel amacı, ders seçim süreçlerini yönetmenin yanı sıra yazılım kalitesini güvence altına almak için Unit Test, Integration Test ve Selenium E2E Test süreçlerini uygulamaktır. Ayrıca Docker ve Jenkins kullanılarak CI/CD süreçleri ele alınmıştır.

---

##  Projenin Amacı

- Katmanlı mimari prensiplerine uygun, sürdürülebilir ve test edilebilir bir **Spring Boot** uygulaması geliştirmek.
- Ders seçimi sırasındaki iş kurallarını (**kredi sınırı, kontenjan kontrolü, sınıf/yıl uyumluluğu ve ön koşul doğrulaması**) modüler yapıda yönetmek.
- **JUnit 5 & Mockito** ile hızlı ve izole birim testleri (Unit Tests) yazmak.
- **Spring Boot Test** ile servis, veritabanı (Repository), controller ve DTO serileştirme süreçlerini kapsayan entegrasyon testleri (Integration Tests) gerçekleştirmek.
- **Selenium WebDriver** kullanarak kullanıcı (öğrenci ve danışman) senaryolarını uçtan uca (E2E) otomatize etmek.
- **Docker, Docker Compose ve Jenkins** ile uygulamanın konteynerizasyon ve sürekli entegrasyon (CI/CD) altyapısını kurmak.

---

##  Proje Mimarisi ve Klasör Yapısı

```text
src/
├── main/
│   ├── java/com/example/course/
│   │   ├── controller/     # Student, Advisor, Department, Semester & GlobalExceptionHandler
│   │   ├── dto/            # Request / Response veri transfer nesneleri
│   │   ├── entity/         # Student, Advisor, Course, Enrollment, Department, Semester, CoursePrerequisite
│   │   ├── repository/     # Spring Data JPA arayüzleri
│   │   ├── service/        # İş mantığı arayüzleri ve impl/ sınıfları
│   │   └── validation/     # ClassYear, Credit, Prerequisite ve Quota doğrulama sınıfları
│   └── resources/
│       ├── static/         # HTML sayfaları
│       ├── application.properties
│       └── data.sql        # Başlangıç verileri
└── test/
    ├── java/com/example/course/
    │   ├── unit/           # JUnit 5 & Mockito birim testleri
    │   ├── integration/    # Katmanlar arası entegrasyon testleri (*IT.java)
    │   └── selenium/       # Uçtan uca (E2E) tarayıcı testleri
    └── resources/
        ├── application.properties
        └── test-data.sql   # Test ortamı verileri
```

---

##  Temel Özellikler ve İş Kuralları

- **Öğrenci İşlemleri:** Ders seçme, kayıt talebi oluşturma ve mevcut kayıtlarını görüntüleme (`StudentController`, `course-selection.html`, `student.html`).
- **Danışman İşlemleri:** Öğrencilerin ders kayıt taleplerini inceleme, onaylama veya reddetme (`AdvisorController`, `advisor.html`).
- **Bölüm ve Dönem Yönetimi:** Bölüm ve akademik dönem bilgilerinin yönetimi (`DepartmentController`, `SemesterController`).
- **İş Kuralı Doğrulamaları (Validations):**
  - `ClassYearValidation`: Öğrencinin sınıf düzeyinin ders için uygunluğunu kontrol eder.
  - `CreditValidation`: Maksimum/minimum kredi limitlerini doğrular.
  - `PrerequisiteValidation`: Dersin ön koşul derslerinin alınıp alınmadığını kontrol eder.
  - `QuotaValidation`: Ders kontenjanının dolu olup olmadığını denetler.
- **Merkezi Hata Yönetimi:** `GlobalExceptionHandler` ile tutarlı hata yanıtları üretilir.

---

## 🧪 Test Senaryoları ve Stratejisi

Projede test süreçleri üç ana katmanda kurgulanmıştır.

### 1. Birim Testleri (Unit Tests)

`src/test/.../unit/`

Dış bağımlılıklardan (veritabanı vb.) izole edilerek **JUnit 5** ve **Mockito** ile yazılmıştır.

- **Servis Testleri:**
  - `StudentServiceImplTest`: Öğrenci ders seçimi iş akışı ve hata senaryoları.
  - `AdvisorServiceImplTest`: Danışman onay/ret kararlarının yönetimi.
  - `DepartmentServiceImplTest` ve `SemesterServiceImplTest`: Bölüm ve dönem servis mantıkları.
- **Doğrulama (Validation) Testleri:**
  - `ClassYearValidationTest`, `CreditValidationTest`, `PrerequisiteValidationTest`, `QuotaValidationTest`: İş kurallarının geçerli ve sınır/hata durumlarını kontrol eder.

### 2. Entegrasyon Testleri (Integration Tests)

`src/test/.../integration/`

Bileşenlerin bir arada ve veritabanı katmanıyla etkileşimini test eder.

- `ControllerIT`: REST API uç noktalarının HTTP durum kodları ve yanıt doğrulamaları.
- `StudentServiceIT`, `AdvisorServiceIT`, `DepartmentServiceIT`, `SemesterServiceIT`: Servislerin gerçek veritabanı sorgularıyla uyumu.
- `RepositoryIT`: JPA repository metotlarının `test-data.sql` üzerinde doğrulanması.
- `DtoSerializationIT`: DTO nesnelerinin JSON serileştirme ve deserileştirme kontrolü.

### 3. Uçtan Uca (E2E) Testler

`src/test/.../selenium/`

**Selenium WebDriver** kullanılarak kullanıcı senaryoları simüle edilir.

- `StudentCourseSelectionE2E`: Öğrencinin arayüzden ders seçip sonuç ekranını (`course-result.html`) görmesi.
- `AdvisorApprovalE2E`: Danışmanın bekleyen ders kayıt taleplerini onaylama/reddetme akışı.
- `EnrollmentListE2E`: Kayıtlı derslerin `enrollments.html` sayfasında listelenmesi.

---

##  Kullanılan Teknolojiler

- **Java:** Java 21
- **Backend:** Spring Boot 3.4.0, Spring Web
- **Frontend:** HTML5, Thymeleaf
- **Database:** H2 Database
- **ORM:** Spring Data JPA / Hibernate
- **Test:** JUnit 5, Mockito, Spring Boot Test
- **E2E:** Selenium WebDriver, WebDriverManager
- **Code Coverage:** JaCoCo
- **Build & CI/CD:** Maven, Jenkins, Docker, Docker Compose

---

##  Kurulum ve Çalıştırma

### Gereksinimler

- Java 21 (JDK)
- Maven veya proje içindeki Maven Wrapper dosyaları (`mvnw` / `mvnw.cmd`)
- Selenium E2E testleri için Google Chrome
- İsteğe bağlı: Docker ve Docker Compose

### Yerelde Çalıştırma

```bash
# Projeyi klonlayın
git clone <repo-url>
cd university-course-selection-test

# Maven ile
mvn spring-boot:run

# Windows - Maven Wrapper
.\mvnw.cmd spring-boot:run

# Linux / macOS - Maven Wrapper
./mvnw spring-boot:run
```

Uygulama `8082` portu üzerinden çalışır.

### Testleri Çalıştırma

```bash
# Tüm testleri çalıştır
mvn test

# Birim testleri
mvn test "-Dtest=*Test"

# Entegrasyon testleri
mvn test "-Dtest=*IT"

# Selenium E2E testleri
mvn test "-Dtest=*E2E"

# Belirli bir test sınıfını çalıştır
mvn test -Dtest=StudentServiceImplTest
```

### Docker ile Çalıştırma

```bash
docker-compose up --build
```

---

##  CI/CD Pipeline

Projede Jenkins kullanılarak Maven ile derleme, Docker tabanlı uygulama çalıştırma ve otomatik test süreçlerini içeren bir pipeline yapılandırılmıştır.

Pipeline aşağıdaki aşamalardan oluşmaktadır:

1. **Backend Build**
2. **Docker Container**
3. **Unit Tests**
4. **Integration Tests**
5. **Selenium E2E Tests**

Test sonuçları Jenkins üzerinden takip edilebilmektedir.

---

##  Test Sonuçları ve Kod Kapsamı

Test süreçleri tamamlandıktan sonra toplam test sayısı, başarılı test sayısı ve JaCoCo kod kapsamı sonuçları bu bölümde paylaşılacaktır.

### JaCoCo Code Coverage

JaCoCo raporu testlerin çalıştırılmasının ardından aşağıdaki konumda oluşturulur:

```text
target/site/jacoco/index.html
```

<!-- JaCoCo ekran görüntüsü buraya eklenecek -->

---

##  Ekran Görüntüleri

### Jenkins Pipeline

<!-- Jenkins başarılı pipeline ekran görüntüsü -->

### JaCoCo Report

<!-- JaCoCo rapor ekran görüntüsü -->

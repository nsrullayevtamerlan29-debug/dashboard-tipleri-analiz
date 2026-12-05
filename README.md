<h1 align="center">VOT GRAFT · Dashboard tiplərinin analizi və konsept dizaynı</h1>

<p align="center"><b>16 dashboard tipinin müqayisə matrisi · 18 idarəetmə paneli konsepti · VoT GRAft ERP təqdimatı</b><br>
Tamerlan Nəsrullayev və VOT Agency komandası · Şəki & Bakı</p>

<p align="center"><img src="vizuallar/13-icraci-komanda-merkezi.jpg" width="900" alt="VOT GRAFT icraçı komanda mərkəzi"></p>

---

## Biz nə edirik?
**VOT Agency** olaraq komandamla biznes sahiblərinin gündəlik işini asanlaşdıran **rəqəmsal sistemlər** hazırlayırıq: idarəetmə panelləri (dashboard), CRM, ERP və avtomatlaşdırma. Məqsədimiz sadədir: sahibkar vaxtını cədvəllərə və hesabatlara yox, qərar verməyə sərf etsin, biznes daha tez böyüsün.

Bu repo həmin işin **analiz və dizayn mərhələsidir**: əvvəl hansı dashboard tipinin kimə və nə üçün lazım olduğunu araşdırırıq, sonra onun necə görünəcəyini dizayn edirik.

> ℹ️ Vizuallar **konsept dizaynlardır**: Google Gemini ilə yaradılıb, işləyən proqram deyil. Ekranlardakı adlar və rəqəmlər nümunədir.

## Analiz matrisi: qısa baxış
[`Dashboard_Tipleri_Analiz_Matrisi.xlsx`](Dashboard_Tipleri_Analiz_Matrisi.xlsx): hər dashboard tipi üçün nə iş gördüyü, nələri göstərdiyi, nümunə KPI-lar və kim üçün olduğu.

| Qrup | Dashboard tipləri |
|---|---|
| **I. Funksional / idarəetmə** | Strateji · Analitik · Operativ · Taktiki |
| **II. Biznes sahələri** | Marketinq · Satış · Maliyyə · E-ticarət · HR · Müştəri xidmətləri · Təchizat və logistika |
| **III. Texniki və spesifik** | IT monitorinq · Layihə idarəetməsi · Sosial media dinləmə · İcraçı (C-suite) · Şəxsi məhsuldarlıq |

---

## VoT GRAft ERP: vahid sistem ideyası
Ayrı-ayrı panellər bir sistemdə birləşəndə nə alınır? Bunu 7 slaydlıq təqdimatda göstərmişik ([`VoT GRAft ERP Presentation.pdf`](VoT%20GRAft%20ERP%20Presentation.pdf)).

<p align="center">
<img src="teqdimat/slayd-01.jpg" width="49%" alt="VoT GRAft ERP: başlıq">
<img src="teqdimat/slayd-02.jpg" width="49%" alt="Sistemin əsas komponentləri">
</p>

Sistemin 4 komponenti:
1. **Qlobal Dashboard:** strateji analiz, rəhbərlik qərarları üçün ümumi mənzərə.
2. **CRM sistemi:** satış və lead idarəetməsi, satış hunisinin optimallaşdırılması ([CRM repo](https://github.com/nsrullayevtamerlan29-debug/crm-sistemleri-analiz)).
3. **Multi-Biznes Dashboard:** bir neçə biznes istiqamətinin (məsələn, turizm layihəsi və marketplace) gündəlik əməliyyatlarını bir ekranda izləmək.
4. **Korporativ ERP:** pul axını, logistika, zaman xətti və anbar qalıqları ([ERP repo](https://github.com/nsrullayevtamerlan29-debug/erp-sistemleri-analiz)).

<p align="center">
<img src="teqdimat/slayd-05.jpg" width="49%" alt="Korporativ ERP: panel arxitekturası">
<img src="teqdimat/slayd-06.jpg" width="49%" alt="Anbar doluluq analizi">
</p>

---

## Konsept dizaynlar

### 🧭 Strateji və icraçı panellər (sahibkar, CEO, investor üçün)
<img src="vizuallar/01-strateji-dashboard.jpg" width="100%" alt="Strateji dashboard">

**Strateji dashboard.** İllik təkrarlanan gəlir (ARR), bazar payı, NPS (müştəri tövsiyə indeksi) və strateji təşəbbüslərin icra faizi. Şirkət uzunmüddətli hədəflərinə nə qədər yaxındır, bir baxışda görünür.

<img src="vizuallar/05-strateji-ceo-paneli.jpg" width="100%" alt="Strateji CEO paneli">

**Strateji CEO paneli.** İllik böyümə (gəlir və EBITDA), AI ilə gələcək proqnozu, şirkətin OKR-ları (hədəf və əsas nəticələr), bazar payının regionlara görə analizi, müştəri saxlama, NPS və işçi bağlılığı.

<img src="vizuallar/11-idare-heyeti-paneli.jpg" width="100%" alt="İdarə heyəti paneli">

**İdarə heyəti iclası üçün panel.** 2020–2024 gəlir və EBITDA, 2025–2026 proqnozu, rüblük OKR-ların statusu, rəqiblərlə müqayisədə bazar payı və strateji KPI-lar. İclasda ekrana çıxarılıb danışılmaq üçün hazırlanıb.

<img src="vizuallar/13-icraci-komanda-merkezi.jpg" width="100%" alt="İcraçı komanda mərkəzi">

**İcraçı komanda mərkəzi.** Ümumi gəlir, EBITDA marjası, satış artımı, marketinqin gəlirliliyi (ROI) və şirkətin "sağlamlıq balı". Strateji hədəflərin icrası, pul axını, regionlara görə satış, ən böyük müştərilər və **AI tövsiyələri** (məsələn, "bu regionda tələb artır").

<img src="vizuallar/08-vahid-muessise-sistemi.jpg" width="100%" alt="Vahid müəssisə sistemi">

**Vahid müəssisə sistemi (ERP + CRM + BI).** Maliyyə, satış, HR, əməliyyat, marketinq və AI analitikası bir böyük ekranda. Bütün şöbələrin datasını bir yerə yığmaq ideyasının ən geniş variantıdır.

### 🎯 Taktiki və operativ panellər (şöbə rəhbəri, növbə rəhbəri üçün)
<img src="vizuallar/03-taktiki-hedef-paneli.jpg" width="100%" alt="Taktiki hədəf paneli">

**Taktiki hədəf paneli.** Rüblük və illik hədəfə çatma faizi (spidometr kimi göstəricilər), gəlir trendi, bazar payı, NPS və regionlara görə satış nöqtələri. Şöbə rəhbərinin "bu ay hədəfə çatırıqmı?" sualına cavab verir.

<img src="vizuallar/04-operativ-canli-izleme.jpg" width="100%" alt="Operativ canlı izləmə">

**Operativ canlı izləmə.** Saytdakı canlı istifadəçi sayı, serverin işləmə faizi, sistem yükü, trafik və **anomaliya xəbərdarlıqları** (məsələn, "bu regionda trafik qəfil artdı"). Hər şey real vaxtda yenilənir: yaşıl qaydasındadır, qırmızı müdaxilə tələb edir.

<img src="vizuallar/09-emeliyyat-erp.jpg" width="100%" alt="Əməliyyat ERP">

**Əməliyyat ERP.** Avadanlığın səmərəliliyi (OEE), anbar dəqiqliyi, vaxtında çatdırılma, istehsal xəttinin canlı vəziyyəti, yük maşınlarının xəritədə izlənməsi və **AI anomaliya xəbərdarlığı** (məsələn, boya kabinəsində temperatur sapması). İş axını avtomatlaşdırması da buradan idarə olunur.

### 💰 Maliyyə
<img src="vizuallar/07-maliyye-komanda-merkezi.jpg" width="100%" alt="Maliyyə komanda mərkəzi">

**Maliyyə komanda mərkəzi.** Xərc strukturu, debitor və kreditor borclar, pul axınının addım-addım dəyişməsi (waterfall), mənfəət-zərər, büdcədən kənarlaşma, xəzinə qalıqları və **AI maliyyə proqnozu**.

<img src="vizuallar/14-maliyye-paneli-sade.jpg" width="100%" alt="Sadə maliyyə paneli">

**Sadə maliyyə paneli.** Xalis mənfəət marjası, EBITDA, gəlir, aylıq pul axını, mənfəət-zərər cədvəli və xərc kateqoriyaları. Kiçik biznes sahibi üçün "pulum hara gedir?" sualına ən sadə cavab.

### 🤝 Satış və CRM
<img src="vizuallar/02-satis-intellekti.jpg" width="100%" alt="Satış intellekti">

**Satış intellekti paneli.** Ümumi gəlir, yeni lead-lər, qazanma faizi, ən yaxşı satıcılar reytinqi, satış hunisi, lead mənbələri, regionlara görə satış xəritəsi və **AI gəlir proqnozu**.

<img src="vizuallar/17-satis-muherriki.jpg" width="100%" alt="Satış mühərriki">

**Satış mühərriki.** Gəlir, qazanma faizi, pipeline dəyəri, bağlanan sövdələşmələr, satış hunisinin mərhələləri, dünya xəritəsində regionların hədəfə çatma faizi və ən yaxşı satıcılar.

<img src="vizuallar/06-crm-satis-pipeline.jpg" width="100%" alt="CRM satış pipeline">

**CRM satış pipeline.** Sövdələşmələr mərhələlərə görə (kvalifikasiya → təklif göndərilib → danışıq → qazanıldı). Hər sövdələşmə kartında dəyər, əlaqə şəxsi, son əlaqə və **AI qiyməti** (bağlanma ehtimalı) var, növbəti addım da göstərilir.

### 📢 Marketinq və e-ticarət
<img src="vizuallar/18-marketinq-analitikasi.jpg" width="100%" alt="Marketinq analitikası">

**Rəqəmsal marketinq komanda mərkəzi.** Reklam xərci, gəlir, ROAS, müştəri qazanma xərci (CAC), Meta Ads və Google Ads müqayisəsi, CTR və konversiya trendləri, lead hunisi, müştəri yolu (customer journey), atribusiya modelləri və **AI marketinq tövsiyələri** (büdcəni hara köçürmək lazımdır).

<img src="vizuallar/12-e-ticaret-paneli.jpg" width="100%" alt="E-ticarət paneli">

**E-ticarət paneli (kompüter və telefon).** Konversiya faizi, orta sifariş dəyəri, gəlir, sifariş sayı, ən çox satılan məhsullar və **tərk edilmiş səbət** analizi. Mağaza sahibi eyni məlumatı telefondan da görür.

### 📊 Analitik və AI panellər
<img src="vizuallar/16-analitik-dashboard.jpg" width="100%" alt="Analitik dashboard">

**Analitik dashboard (data analitik üçün).** Çoxlu filtr (vaxt, seqment, region), istifadə istilik xəritəsi, müştəri itkisi (churn), ROI, LTV, korrelyasiya matrisi və müştəri yolları üzrə reqressiya. Böyük həcmli tarixi datada səbəb-nəticə axtarmaq üçündür.

<img src="vizuallar/15-ai-biznes-intellekti.jpg" width="100%" alt="AI biznes intellekti">

**AI biznes intellekti.** AI köməkçi gündəlik tövsiyələr verir. Müştəri itkisi proqnozu, gəlir proqnozu, əməliyyatlarda anomaliya aşkarlanması, müştəri davranışı şəbəkəsi və maşın öyrənməsi nəticələri də buradadır. Dashboard-un "nə oldu?"dan "nə olacaq və nə etməli?"yə keçdiyi səviyyədir.

### 🗂 Layihə idarəetməsi
<img src="vizuallar/10-layihe-idareetme.jpg" width="100%" alt="Layihə idarəetmə paneli">

**Layihə idarəetmə paneli.** Layihənin tamamlanma faizi, vaxtında çatdırılma, Gantt cədvəli, kanban lövhəsi, komandanın yüklənməsi və tapşırıqların irəliləyişi. Agentlik və xidmət komandaları üçündür.

---

## Fayllar
| Fayl / qovluq | Nədir |
|---|---|
| [`Dashboard_Tipleri_Analiz_Matrisi.xlsx`](Dashboard_Tipleri_Analiz_Matrisi.xlsx) | 16 dashboard tipinin analiz matrisi |
| [`VoT GRAft ERP Presentation.pdf`](VoT%20GRAft%20ERP%20Presentation.pdf) | Vahid sistem təqdimatı (7 slayd) |
| [`teqdimat/`](teqdimat/) | Təqdimatın slaydları (şəkil) |
| [`vizuallar/`](vizuallar/) | Konsept dizaynlar: veb üçün yüngül JPG |
| [`vizuallar/orijinal/`](vizuallar/orijinal/) | Tam ölçülü PNG-lər |

## Əlaqəli layihələr
- [ERP sistemlərinin analizi](https://github.com/nsrullayevtamerlan29-debug/erp-sistemleri-analiz): 13 ERP tipi, 16 konsept
- [CRM sistemlərinin analizi](https://github.com/nsrullayevtamerlan29-debug/crm-sistemleri-analiz): 13 CRM tipi, 16 konsept, interaktiv demo

## Müəllif və təhsil
**Tamerlan Nəsrullayev**: VOT Agency-nin qurucusu və rəhbəri. Komandası ilə bizneslər üçün rəqəmsal sistemlər, AI avtomatlaşdırma və sosial media həlləri hazırlayır.

| Təhsil | İstiqamət | Dövr |
|---|---|---|
| **ELLIN MMC** | Proqramlaşdırma, Fullstack (Frontend və Backend): HTML/CSS, JavaScript, React, C#/.NET, REST API, SQL | 2026, davam edir |
| **Div Academy** | IT Business Analysis: SDLC, Agile/Scrum, tələblərin toplanması, BPMN, UML, Jira, SQL | 2026, davam edir |
| **Şəki Dövlət Texniki Kolleci** | Nəqliyyat vasitələrinin texniki istismarı | 2022 – 2025 |

**Hakatonlar:** Sənaye 4.0 Hakatonu (4SİM, 2026): [TƏHVİL](https://github.com/nsrullayevtamerlan29-debug/hacaton-senaye), zavod üçün AI növbə təhvili · Openwave Açıq İnnovasiya Proqramı: komanda kapitanı

## Biznesiniz üçün belə bir sistem lazımdır?
Komandamla birlikdə biznesinizin necə işlədiyini öyrənir, ehtiyacı müəyyən edir və işinizi asanlaşdıran rəqəmsal həll qururuq.
**Tamerlan Nəsrullayev**, VOT Agency · [LinkedIn](https://www.linkedin.com/in/tamerlan-nesrullayev-7a6707351) · [votagency.info.az](https://www.votagency.info.az) · [GitHub](https://github.com/nsrullayevtamerlan29-debug)

# Graph Report - brn-satis  (2026-12-14)

## Corpus Check
- Corpus is ~39,765 words - fits in a single context window. You may not need a graph.

## Summary
- 299 nodes · 822 edges · 15 communities (9 shown, 6 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 35 edges (avg confidence: 0.86)
- Token cost: 407,889 input · 0 output

## Community Hubs (Navigation)
- Kasa ve Satış Sepeti
- Bulut Senkron ve Oturum
- Kurulum ve Kullanım Dokümanı
- Cari Hesap ve Fiş Ayarları
- e-Fatura Köprüsü
- Personel ve Maaş
- Supabase Veritabanı Şeması
- Barkod, Kamera ve Excel
- Tedarikçi Fiyatları
- Service Worker Önbelleği
- Ürün Sıralama

## God Nodes (most connected - your core abstractions)
1. `toast()` - 37 edges
2. `renderAktif()` - 31 edges
3. `faturaForm()` - 31 edges
4. `closeModal()` - 28 edges
5. `openModal()` - 26 edges
6. `completeSale()` - 25 edges
7. `openProductForm()` - 22 edges
8. `kaydet()` - 20 edges
9. `openStockIn()` - 19 edges
10. `urunAlimEkrani()` - 19 edges

## Surprising Connections (you probably didn't know these)
- `kaydetCok()` --implements--> `Offline-first local-then-cloud sync`  [INFERRED]
  index.html → index.html  _Bridges community 0 → community 1_
- `D in-memory collections (Map per koleksiyon)` --shares_data_with--> `IndexedDB store kayit`  [INFERRED]
  index.html → index.html  _Bridges community 3 → community 1_
- `completeSale()` --calls--> `parseNum()`  [EXTRACTED]
  index.html → index.html  _Bridges community 5 → community 0_
- `faturaForm()` --calls--> `parseNum()`  [EXTRACTED]
  index.html → index.html  _Bridges community 5 → community 4_
- `excelIndir()` --calls--> `toast()`  [EXTRACTED]
  index.html → index.html  _Bridges community 5 → community 7_

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Offline-first write and cloud sync flow** — index_kaydetcok, index_idbyerelkaydet, index_esitle, index_gonder, index_cek, index_uzaktangeldi, index_abone, index_bulut, index_supabase_brn_kayitlar [EXTRACTED 1.00]
- **Startup, login and company selection flow** — index_basla, index_girisekrani, index_girissonrasi, index_firmasec, index_uygulamaac, index_supabase_brn_uyeler [EXTRACTED 1.00]
- **e-Invoice issuing flow via Trendyol (bridge or portal)** — index_faturaform, index_efkgonder, index_trendyolgovde, index_efkistek, index_portalaktarim, index_efatura_kopru, index_trendyol_efaturam_portal [EXTRACTED 1.00]
- **Kurulum akışı (Supabase şema, config, Pages, Auth URL)** — readme_supabase, brn_schema, readme_config_js, readme_github_pages, readme_auth_url_configuration [EXTRACTED 1.00]
- **Otomatik e-Fatura kesim akışı** — readme_fatura, readme_efatura_kopru, readme_kurulum_cmd, readme_baslat_cmd, readme_dpapi, readme_trendyol_efaturam [EXTRACTED 1.00]
- **Çevrimdışı çok-kasa tutarlılığı** — readme_offline_sync, readme_realtime_multi_register, readme_stok_hesaplama, readme_soft_delete, readme_supabase [INFERRED 0.85]

## Communities (15 total, 6 thin omitted)

### Community 0 - "Kasa ve Satış Sepeti"
Cohesion: 0.10
Nodes (53): addToCart(), barkodUret(), beep(), cariSec(), cihaz device settings (localStorage brn-cihaz: kasa, kagit, otoYazdir), clearCart(), completeSale(), etiketPenceresi() (+45 more)

### Community 1 - "Bulut Senkron ve Oturum"
Cohesion: 0.08
Nodes (46): abone(), basla(), bekleyenGuncelle(), bulut (Supabase sync API: sayfa/gonder/tek), canliEkle(), cek(), cikisYap(), config.js (window.BRN_AYAR supabaseUrl/Key) (+38 more)

### Community 2 - "Kurulum ve Kullanım Dokümanı"
Cohesion: 0.07
Nodes (37): Arvenato Ön Muhasebe, Supabase Auth URL Configuration (Site URL / Redirect URLs), Barkod etiketi yazdırma, BASLAT.cmd, brn-guncelleme-1.sql, BRN Satış Programı, Çalışan ekleme, Kamerayla barkod okutma (telefon) (+29 more)

### Community 3 - "Cari Hesap ve Fiş Ayarları"
Cohesion: 0.08
Nodes (36): cariAra(), cariBakiye(), cariBakiyeler(), cariEkstre(), cariHareketleri(), D in-memory collections (Map per koleksiyon), faturaAyar(), faturaSatistan() (+28 more)

### Community 4 - "e-Fatura Köprüsü"
Cohesion: 0.12
Nodes (27): BRN e-Fatura Köprüsü (localhost:8796 bridge), efkAyarCiz(), efkDurum(), efkGonder(), efkIstek(), efkPdf(), faturaBas(), faturaForm() (+19 more)

### Community 5 - "Personel ve Maaş"
Cohesion: 0.29
Nodes (29): avansEkrani(), cariDetay(), cariForm(), closeModal(), hakEdis(), hizliYonet(), idUret(), izinEkrani() (+21 more)

### Community 6 - "Supabase Veritabanı Şeması"
Cohesion: 0.20
Nodes (12): brn_kayitlar_damga, brn_kayitlar_esitleme_idx, public.brn_firma_olustur(), public.brn_firmalar, public.brn_guncelleme_damgasi(), public.brn_kayitlar, public.brn_sahip_mi(), public.brn_uye_cikar() (+4 more)

### Community 7 - "Barkod, Kamera ve Excel"
Cohesion: 0.12
Nodes (12): barkodGecerli(), eanKontrol(), etiketBas(), excelIndir(), faturaXml(), kameraAc(), kamOzellikler(), html5-qrcode library (CDN) (+4 more)

### Community 8 - "Tedarikçi Fiyatları"
Cohesion: 0.24
Nodes (10): Supabase edge function brn-tedarik (live supplier price/cart), Koleksiyon: tedarikci, Koleksiyon: tfiyat, renderTedarik(), Tedarikçiler (suppliers) screen, tdCanliCiz(), tdCanliGetir(), tdFonk() (+2 more)

## Knowledge Gaps
- **19 isolated node(s):** `Supabase table brn_firmalar`, `RPC brn_firma_olustur`, `RPC brn_uyeleri_listele`, `RPC brn_uye_ekle`, `RPC brn_uye_cikar` (+14 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 46 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `toast()` connect `Personel ve Maaş` to `Kasa ve Satış Sepeti`, `Bulut Senkron ve Oturum`, `e-Fatura Köprüsü`, `Barkod, Kamera ve Excel`, `Tedarikçi Fiyatları`?**
  _High betweenness centrality (0.119) - this node is a cross-community bridge._
- **What connects `Supabase table brn_firmalar`, `RPC brn_firma_olustur`, `RPC brn_uyeleri_listele` to the rest of the system?**
  _19 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Kasa ve Satış Sepeti` be split into smaller, more focused modules?**
  _Cohesion score 0.1005260081823495 - nodes in this community are weakly interconnected._
- **Why does `renderAktif()` connect `Personel ve Maaş` to `Kasa ve Satış Sepeti`, `Bulut Senkron ve Oturum`, `Cari Hesap ve Fiş Ayarları`, `e-Fatura Köprüsü`, `Tedarikçi Fiyatları`?**
  _High betweenness centrality (0.084) - this node is a cross-community bridge._
- **Should `Bulut Senkron ve Oturum` be split into smaller, more focused modules?**
  _Cohesion score 0.07686274509803921 - nodes in this community are weakly interconnected._
- **Why does `faturaForm()` connect `e-Fatura Köprüsü` to `Kasa ve Satış Sepeti`, `Bulut Senkron ve Oturum`, `Cari Hesap ve Fiş Ayarları`, `Personel ve Maaş`?**
  _High betweenness centrality (0.060) - this node is a cross-community bridge._
- **Should `Kurulum ve Kullanım Dokümanı` be split into smaller, more focused modules?**
  _Cohesion score 0.06707317073170732 - nodes in this community are weakly interconnected._
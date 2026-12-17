# tool-plugin

Katalog plugin dan tool untuk UI/UX, technical specification, prototyping dan developer handoff.

> Repo ini menyimpan maklumat dan rujukan plugin, bukan source code atau pakej pemasangan plugin pihak ketiga.

## Indeks katalog

| Plugin | Kategori | Kegunaan utama | Bahagian teknikal |
| --- | --- | --- | --- |
| [Figma](#figma) | Design system · Specification · Handoff | Design UI, dokumentasi keputusan dan hubungkan design dengan implementation | Design context, variables, interaction context, Code Connect |
| [MagicPath](#magicpath) | Prototyping · Design to code | Bina prototype interaktif dan sambung implementation | Export React dan TypeScript, inspect component, component code context |
| [Mobbin](#mobbin) | UX research · Reference | Cari screen, section dan flow daripada produk sebenar | Rujukan corak UI/UX; bukan tool technical specification |
| [Product Design](#product-design) | Product exploration · UX audit · Prototyping | Perincikan brief, audit flow dan bina prototype untuk review | Prototype daripada live URL dan interaksi daripada screenshot; sokongan specs terperinci belum disahkan |

## Figma

- **Laman rasmi:** https://www.figma.com/
- **Jenis integrasi:** Plugin Figma untuk ChatGPT/Codex.
- **Sesuai untuk:** Design system, specification dan developer handoff.

### Capability yang disahkan dalam direktori plugin

- Baca design context, metadata, screenshot dan variable definitions.
- Dapatkan interaction context dan motion context.
- Cari design system serta baca library guidelines.
- Gunakan Code Connect untuk memetakan komponen design kepada komponen kod.
- Susun keputusan implementation menjadi Spec.

**Contoh penggunaan:** Semak design sedia ada, dapatkan tokens dan interaction context, kemudian sediakan specification untuk developer.

**Batasan:** Akses bergantung pada fail, library dan akaun yang disambungkan. Kualiti spec bergantung pada maklumat yang tersedia dalam design.

**Rujukan direktori:** `figma`  
**Plugin ID:** `plugin_connector_68df038e0ba48191908c8434991bbac2`

## MagicPath

- **Jenis integrasi:** Plugin MagicPath untuk ChatGPT/Codex.
- **Sesuai untuk:** Wireframe, user journey, prototype interaktif dan design to code.

### Capability yang disahkan dalam direktori plugin

- Bina website interface, app interface dan dashboard pada shared canvas.
- Bina flowchart, wireframe dan user journey daripada idea atau requirements.
- Gunakan reusable themes.
- Inspect component, baca component code context dan dapatkan project export.
- Dalam coding environment dengan file access, adapt React UI sedia ada atau export komponen React dan TypeScript.

**Contoh penggunaan:** Bina prototype dashboard dengan interaksi, kemudian export komponen untuk disambung dalam aplikasi.

**Batasan:** Export kod perlu disemak dalam konteks aplikasi sebenar. Direktori tidak mengesahkan bahawa export merangkumi backend, ujian atau keseluruhan aplikasi production.

**Rujukan direktori:** `app-6a883213fb288191aa91f89a5db31f60`  
**Plugin ID:** `plugin_asdk_app_6a883213fb288191aa91f89a5db31f60`

## Mobbin

- **Laman rasmi:** https://mobbin.com/
- **Jenis integrasi:** Plugin dengan Mobbin MCP dan skill untuk menggunakan rujukan design.
- **Sesuai untuk:** Research UX, perbandingan flow dan rujukan corak UI.

### Capability yang disahkan dalam direktori plugin

- Cari screens, flows dan sections.
- Simpan rujukan dalam collections.
- Baca kandungan collection dan tambah comments.
- Gunakan rujukan aplikasi sebenar untuk membantu redesign mengikut design system sendiri.

**Contoh penggunaan:** Kumpulkan rujukan onboarding atau checkout, bandingkan susunan flow dan catat rasional keputusan design.

**Batasan:** Bukan sumber technical specification projek sendiri. Rujukan visual tidak mengesahkan implementation dalaman produk asal.

**Rujukan direktori:** `app-69fdb9081018819193707354f21b366e`  
**Plugin ID:** `plugin_asdk_app_69fdb9081018819193707354f21b366e`

## Product Design

- **Jenis integrasi:** Plugin Product Design untuk ChatGPT/Codex.
- **Sesuai untuk:** Product brief, penerokaan arah design, UX audit dan prototype review.

### Capability yang dinyatakan dalam direktori plugin

- Mulakan kerja dengan mengesahkan brief.
- Teroka pilihan arah produk dan audit user flows.
- Bina prototype daripada live URL.
- Jadikan screenshot statik sebagai prototype interaktif.

**Contoh penggunaan:** Audit flow produk sedia ada dan hasilkan prototype perubahan untuk review pasukan.

**Batasan:** Direktori tidak menyenaraikan tools teknikal untuk entri ini. Export kod, design tokens dan penjanaan technical specification terperinci belum disahkan.

**Rujukan direktori:** `product-design`  
**Plugin ID:** `Plugin_fa77aec24fc08191bc6e57f377126d76`

## Pilihan mengikut kerja

| Kerja | Pilihan |
| --- | --- |
| Research dan rujukan UI/UX | Mobbin |
| Design system, design context dan specification | Figma |
| Prototype interaktif dengan laluan ke React/TypeScript | MagicPath |
| Product exploration dan audit user flow | Product Design |

## Skop technical specification

Gunakan senarai ini sebagai checklist dokumentasi projek. Ini ialah sasaran kandungan spec, bukan jaminan output automatik setiap plugin.

- **Layout:** Grid, spacing, sizing, alignment dan responsive breakpoints.
- **Visual:** Typography, warna, tokens, icon dan assets.
- **Komponen:** Variants, properties serta default, hover, focus, disabled dan loading states.
- **Interaksi:** Navigation, transitions, keyboard behaviour dan fokus.
- **Data:** Input rules, validation, empty states, error states dan loading behaviour.
- **Accessibility:** Labels, contrast, tab order dan screen reader expectations.
- **Handoff:** Pemetaan komponen kod, dependencies, acceptance criteria dan perkara yang belum diputuskan.

## Sumber dan penyelenggaraan

- Sumber capability: hasil carian direktori plugin ChatGPT/Codex pada **17 Disember 2026**.
- Kata carian: `UI UX design specification handoff` dan `Figma`.
- Cari nama plugin dalam [direktori plugin](https://chatgpt.com/plugins) untuk pilihan pemasangan.
- Capability, akses dan pelan boleh berubah; semak semula sebelum digunakan.
- Untuk tambah entri, sertakan kategori, kegunaan, capability yang disahkan, batasan, sumber dan tarikh semakan.

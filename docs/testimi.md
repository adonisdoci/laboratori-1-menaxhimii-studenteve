# Raporti i Testimit të Aplikacionit

## Seminar–Laboratori 1
Lënda: Inxhinieri Programesh

Projekti: Menaxhimi i Studentëve

## 1. Qëllimi

Verifikimi i funksionaliteteve të aplikacionit
për menaxhimin e studentëve.

## 2. Mjedisi i testimit

- Platforma: StackBlitz
- Gjuhët: HTML, CSS, JavaScript
- Ruajtja e të dhënave: localStorage
- Versionimi: Git dhe GitHub
- Shfletuesi: Plotësohet nga studenti

## 3. Rastet e testimit

### TC-01 – Regjistrimi i studentit

Veprimi:
Regjistro "Arlind Alla".

Rezultati i pritshëm:
Studenti shfaqet në listë.

Rezultati aktual:
[Arlind Alla]

Statusi: [PASS]

### TC-02 – Regjistrimi i dyfishtë

Veprimi:
Regjistro sërish "Arlind Alla".

Rezultati i pritshëm:
Shfaqet mesazh gabimi dhe studenti
nuk regjistrohet dy herë.

Rezultati aktual:
[Ky student është regjistruar më parë.]

Statusi: [PASS]

### TC-03 – Validimi i karaktereve

Veprimi:
Regjistro "Arlind123".

Rezultati i pritshëm:
Aplikacioni refuzon emrin.

Rezultati aktual:
[Emri duhet të përmbajë vetëm shkronja dhe ndarës të vlefshëm.]

Statusi: [PASS]

### TC-04 – Modifikimi i studentit

Veprimi:
Ndrysho "Arlind Alla" në "Arlind Hoxha".

Rezultati i pritshëm:
Lista përditësohet me emrin e ri.

Rezultati aktual:
[Arlind Hoxha]

Statusi: [PASS]

### TC-05 – Fshirja e studentit

Veprimi:
Fshi studentin e regjistruar.

Rezultati i pritshëm:
Studenti largohet nga lista dhe
numri total zvogëlohet me një.

Rezultati aktual:
[Nuk ka studentë të regjistruar.]

Statusi: [PASS]

### TC-06 – Ruajtja e të dhënave

Veprimi:
Regjistro një student dhe rifresko faqen.

Rezultati i pritshëm:
Studenti mbetet i regjistruar.

Rezultati aktual:
[Arlind Alla]

Statusi: [PASS]

### TC-07 – Kërkimi i studentit

Veprimi:
Shkruaj një pjesë të emrit në kërkim.

Rezultati i pritshëm:
Shfaqen vetëm studentët që përputhen.

Rezultati aktual:
[Arlind Alla]

Statusi: [PASS]

### TC-08 – Lista bosh

Veprimi:
Fshi të gjithë studentët.

Rezultati i pritshëm:
Shfaqet mesazhi:
"Nuk ka studentë të regjistruar."

Rezultati aktual:
[Nuk ka studentë të regjistruar.]

Statusi: [PASS]

## 4. Përmbledhja e testimit

Numri i testeve: 8

Teste të suksesshme: [8]

Teste të dështuara: [0]

Problemet e identifikuara:
[0]

## 5. Përfundime

Përshkruani nëse aplikacioni përmbush
kërkesat funksionale të laboratorit.
Aplikacioni i plotëson të gjitha kërkesat funksionale të laboratorit: regjistrimin, parandalimin e dublikimeve, validimin e emrit, modifikimin, fshirjen, ruajtjen në `localStorage`, kërkimin dhe trajtimin e listës bosh (8/8 teste me status `PASS`).

Shpjegoni problemet e evidentuara
dhe përmirësimet e nevojshme.
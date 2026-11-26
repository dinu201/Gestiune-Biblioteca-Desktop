# Gestiune-Biblioteca-Desktop (Cărturești)

Aplicație desktop pentru gestionarea și consultarea catalogului unei biblioteci, oferind funcționalități de căutare, filtrare avansată, vizualizare noutăți și evidența împrumuturilor.

## Structura repository-ului
- `docs/` – Documentația proiectului, cerințele funcționale (`RF`) și nefuncționale (`RNF`).
- `diagrams/` – Diagrama UML și schema arhitecturală.
- `prototype/` – Capturi de ecran și linkul către prototipul interactiv din Figma.

---

## Arhitectura modulară

```mermaid
flowchart TD
    UI[Nivel Prezentare / UI<br/>Catalog, Cărți noi, Împrumuturi, Filtru] --> BL[Nivel Logică / Business Logic<br/>Motor de filtrare, Gestiune împrumuturi, Validări]
    BL --> DA[Nivel Date / Data Access<br/>Bază de date / Fișiere: Cărți, Utilizatori, Împrumuturi]
```

---

## Diagrama UML

![Diagrama UML](diagrams/diagrama-uml.png)

---

## Prototip Interfață (Figma)

Prototipul conține 4 ecrane principale interconectate prin bara de navigare superioară:
1. **Desktop - 1 (Catalog principal – Cărturești):** Afișează grila principală de cărți cu coperți și titluri.
2. **Desktop - 2 (Împrumutul tău):** Afișează lista împrumuturilor active sau mesajul *„La moment nu aveți nici-un împrumut”*.
3. **Desktop - 3 (Cărți noi):** Prezintă noutățile din bibliotecă sub formă de carduri cu categorie, titlu, autor și butonul *„Descoperă cartea”*.
4. **Desktop - 4 (Filtru):** Permite căutarea după titlu/autor și filtrarea combinată după categorie, limbă, disponibilitate și ordonare (*Titlu A–Z* / *Cele mai noi*).

![Previzualizare Prototip Figma](prototype/prototip-figma.png)

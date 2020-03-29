## PSK Workflow receptas

0) Susikuriam task'ą atitinkamame projekte (DB, BACK, FRONT)
1) Užsimetam save kaip asignee
     - Reikėtų nepamiršti pakeisti tasko label į "In progress" ir projekte nutempti jį į tą stulpelį
     - NOTE: tasko commitų template: (Brancho_pavadinimas) {trumpas tekstas}. Pvz.: (FRONT_CalendarStart) Bug fixes
2) Padarę taską visų pirma reikėtų jį sumergint į DEV
3) Prieš atiduodant PR įsitikinti, kad jūsų branche yra naujausias masteris
4) Atiduoti PR
     - Pakeisti label į "For Review" ir nustumti projekte į atitinkamą stulpelį
     - Sulinkinti taską su atitinkamu PR
     - Užmesti reviewers ir asignees - visus

### Kas review'ina, tas ir mergina 
     - nebent konfliktuoja - tada jau reikėtų tas, kas darė taską mergina
     - Sumerginus nepamiršti nuimti label'į nuo tasko ir nustumti projekte į stulpelį "Done"
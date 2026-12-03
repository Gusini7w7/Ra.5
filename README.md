Autor: Arnau Barrera Martín
Assignatura: Aplicacions Web
1. Eines de Google
- Gmail: Serveix per enviar, rebre i classificar missatges de correu electrònic.
- Google Drive: Permet guardar documents i arxius al núvol, compartir-los i tenir-los organitzats. És útil per a qualsevol tipus d'usuari.
- Google Docs: És una eina per redactar i modificar documents de text amb altres persones al mateix temps.
- Google Sheets: Permet crear fulls de càlcul, ordenar informació i realitzar operacions matemàtiques.
- Google Slides: S'utilitza per preparar presentacions amb diapositives de manera senzilla.
- Google Calendar: Ajuda a planificar activitats, reunions, cites i recordatoris.
2. Diferències entre IMAP i POP3
IMAP manté els correus guardats al servidor i sincronitza els canvis entre diferents dispositius. En canvi, POP3 descarrega els missatges directament al dispositiu i està més enfocat a consultar-los localment. Per això, IMAP és més recomanable si utilitzem diversos dispositius.
3. Gmail: etiquetes, filtres i resposta automàtica
Criteri	Acció configurada	Resultat
Missatges que contenen «puig»	Afegir etiqueta «institut»	Correcte
Missatges amb la paraula «publicitat»	Arxivar i saltar la safata d'entrada	Correcte
Correus dels professors	Marcar com a importants	Configurat

4. Configuració IMAP i SMTP
Els servidors necessaris per configurar el correu de Gmail són:
Servei	Servidor	Port	Seguretat
IMAP	imap.gmail.com	993	SSL
SMTP	smtp.gmail.com	465	SSL
SMTP	smtp.gmail.com	587	STARTTLS

5. Verificació del funcionament del correu
Hem fet diferents proves per assegurar-nos que totes les opcions del Gmail funcionen correctament.
Prova realitzada	Resultat que esperem	Resultat obtingut
Enviar un correu amb «puig» a l'assumpte	Que rebi l'etiqueta «institut»	Correcte
Enviar un missatge amb «publicitat»	Que no aparegui a la safata principal	Correcte
Rebre un missatge d'un professor	Que es marqui com a important	Correcte
Enviar i respondre un correu entre dos comptes	Que arribin tant el missatge com la resposta	Fet
Comprovar la resposta automàtica	Que aparegui el missatge de vacances	Configurada
Consultar les capçaleres del correu	Localitzar SPF, DKIM, DMARC i Received	Pendent

6. Informació de les capçaleres del correu
- SPF: Serveix per comprovar si el servidor que envia un correu està permès pel domini.
- DKIM: Utilitza una signatura digital per verificar que el missatge és autèntic i no ha estat modificat.
- DMARC: Estableix què s'ha de fer quan un correu no supera les comprovacions SPF o DKIM.
- Received: Mostra els diferents servidors pels quals ha passat un missatge fins a arribar al destinatari.

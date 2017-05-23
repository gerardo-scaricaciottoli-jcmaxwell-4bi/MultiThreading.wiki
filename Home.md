# multithreading

concetti appresi:

- thread
- numeri random
- @Override
- monitor e synchronized
 
# cosa è un thread

Un **thread** è una suddivisione di un programma in uno o più sottoparti in modo da poter essere seguite in modo concorrente.

i threads vengono utilizzati quando c'è la necessità di dover eseguire più operazioni contemporaneamente
ad esempio mentre si effettua un operazione di stampa e si attendono input avremo un thread che si occupa della stampa e uno che si occupa di ricevere ed eseguire gli input in arrivo.

si dichiarano nel seguente modo **Thread nomeThread = new Thread(parametro);**
e si può avviare con **nomeThread.start();**

# generazione numeri random

per avere la possibilità di utilizzare numeri casuali si usa il metodo **Math.random()**.

si possono sorteggiare numeri random nel seguente modo int nomeVar=minimo+(int)(Math.random()*massimo);
          
# utilizzo di @Override

la notazione **@Override** serve per sovrascrivere un metodo che è stato ereditato da una classe o implementato da una interfaccia.

fare l'ovveride di un metodo significa ignorare le azioni di quel metodo nella classe padre e scrivere nuove istruzioni da eseguire nella classe figlio. 

# cosa è un monitor 

un **monitor** (non lo schermo del computer) è in java una classe nella quale si possono istnziare oggetti i quali permetteranno l'utilizzo di un solo thread alla volta; e per fare ciò il metodo deve essere di tipo **synchronized**.

un **metodo synchronized** è definito un metodo "vitale" per il funzionamento del sistema operativo per cui gli oggetti presenti nel monitor saranno utilizzati da un thread alla volta per non creare conflitti.

# prove

**prova del codice con il metodo synchronized**
![](http://i63.tinypic.com/28r2kq0.png)

**prova del codice senza il metodo synchronized**
!![](http://i65.tinypic.com/iz6dsp.png)
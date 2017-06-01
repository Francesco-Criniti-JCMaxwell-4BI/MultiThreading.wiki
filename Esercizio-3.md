#Definizioni:

* wait(): con questo attributo il thread attivo esce dal monitor e aspetta che un altro thread richiami la funzione notify() o notifyAll()

* notify() e notifyAll(): il primo richiama l'ultimo thread in stato di wait(), il secondo invece richiama tutti i threads in stato di wait()

* Enum: le variabili enum o enumerative sono variabili che possono valere dei valori assegnati in fase di dichiarazione, ciò ci permette di rappresentare insiemi ristretti di valori.

Nei Filosofi a Cena, ogni azione che fa un filosofo nel codice è una stringa, infatti si può usare le stringhe per rappresentare i valori possibili. 
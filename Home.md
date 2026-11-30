# Singleton und Observer – Schritt für Schritt

> **Projekt:** Verwaltung von Stadtführungen (JavaFX, MVC)
> **Grundlage:** Vorlesung *Objektorientierte Programmiertechniken*, Kapitel 2, Folien 28–43

---

## Ausgangslage

- Das Projekt ist nach **MVC** aufgebaut:
  - `business.StadtfuerungModel` (Model)
  - `gui.StadtfuerungView` (View)
  - `gui.StadtfuerungControl` (Control)
  - `main.Main` (Start)
- Der Datei-Import läuft bereits über die **Fabrikmethode** (`fileCreatorsSoenmez`).
- Bisher erzeugt das Control sein Model selbst mit `new StadtfuerungModel()`.
- Die Anzeige aktualisiert sich nur, wenn man auf **„Anzeige“** klickt.

## Ziele

| # | Muster | Anforderung |
|---|---|---|
| 1 | **Singleton** | Ein zweites Fenster „Anzeige von Stadtfuehrungen“ soll dieselben Daten zeigen wie das Hauptfenster. Dafür müssen beide Fenster **dasselbe** Model-Objekt benutzen. |
| 2 | **Observer** | Nach einer Eingabe oder einem Import aktualisieren sich **beide** Anzeigen automatisch, ohne Klick auf „Anzeige“. Die Meldung „Die Stadtfuehrung wurde aufgenommen!“ entfällt. |

## Übersicht der Änderungen

| Datei | Package | Singleton | Observer |
|---|---|---|---|
| `StadtfuerungModel.java` | `business` | geändert | geändert |
| `StadtfuerungControl.java` | `gui` | geändert | geändert |
| `StadtfuerungView.java` | `gui` | – | geändert (nur ein Wort) |
| `AnzeigeView.java` | `gui` | **neu** | – |
| `AnzeigeControl.java` | `gui` | **neu** | geändert |
| `Main.java` | `main` | geändert | – |
| `Observable.java` | `ownUtil` | – | **neu** |
| `Observer.java` | `ownUtil` | – | **neu** |

---

# Teil 1: Singleton

## Idee

Ein Singleton stellt sicher, dass von einer Klasse **genau ein Objekt** existiert (Folie 29). Wer das Model braucht, holt es mit `StadtfuerungModel.getInstance()`, nicht mit `new`.

So liest man das UML von Folie 29:

| UML | Java |
|---|---|
| `- theInstance : Singleton = null`, unterstrichen | `private static ... theInstance = null;` (unterstrichen bedeutet `static`) |
| `+ getInstance() : Singleton`, unterstrichen | `public static ... getInstance()` |
| `- Singleton()` (Konstruktor) | `private` Konstruktor |

## Schritt 1.1 – Model zum Singleton machen

Datei: `src/business/StadtfuerungModel.java`

```java
public class StadtfuerungModel {
    private static StadtfuerungModel theInstance = null;   // NEU
    private Stadtfuehrung stadtfuehrung;

    private StadtfuerungModel() {                          // NEU: privater Konstruktor
    }

    public static StadtfuerungModel getInstance() {        // NEU
        if (theInstance == null) {
            theInstance = new StadtfuerungModel();
        }
        return theInstance;
    }

    // ... Rest unverändert
}
```

> **Wichtig:** Schreibt man keinen eigenen Konstruktor, erzeugt Java automatisch einen **öffentlichen**. Deshalb muss der private Konstruktor ausdrücklich da stehen, auch wenn er leer ist.

## Schritt 1.2 – Control holt das Model über `getInstance()`

Datei: `src/gui/StadtfuerungControl.java`, im Konstruktor:

```diff
- this.sModel = new StadtfuerungModel();
+ this.sModel = StadtfuerungModel.getInstance();
```

`new StadtfuerungModel()` würde auch gar nicht mehr kompilieren, weil der Konstruktor jetzt privat ist.

## Schritt 1.3 – Neues Fenster: `AnzeigeView`

Datei: `src/gui/AnzeigeView.java` (neu). Sie hat denselben Aufbau wie `StadtfuerungView`, enthält aber nur Label, Textbereich und Button „Anzeige“.

```java
package gui;

import business.StadtfuerungModel;
import javafx.event.ActionEvent;
import javafx.event.EventHandler;
import javafx.scene.Scene;
import javafx.scene.control.Alert.AlertType;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.TextArea;
import javafx.scene.layout.Pane;
import javafx.scene.text.Font;
import javafx.stage.Stage;
import ownUtil.MeldungsfensterAnzeiger;

public class AnzeigeView {
    private StadtfuerungModel sModel;
    private AnzeigeControl aControl;

    //---Anfang Attribute der grafischen Oberflaeche---
    private Pane pane           = new Pane();
    private Label lblAnzeige    = new Label("Anzeige");
    private TextArea txtAnzeige = new TextArea();
    private Button btnAnzeige   = new Button("Anzeige");
    //-------Ende Attribute der grafischen Oberflaeche-------

    public AnzeigeView(StadtfuerungModel sModel, AnzeigeControl aControl, Stage fensterAnzeige) {
        this.sModel = sModel;
        this.aControl = aControl;

        Scene scene = new Scene(this.pane, 330, 340);
        fensterAnzeige.setScene(scene);
        fensterAnzeige.setTitle("Anzeige von Stadtfuehrungen");
        fensterAnzeige.show();
        this.initKomponenten();
        this.initListener();
    }

    private void initKomponenten() {
        lblAnzeige.setLayoutX(20);
        lblAnzeige.setLayoutY(40);
        lblAnzeige.setFont(new Font("Arial", 24));
        lblAnzeige.setStyle("-fx-font-weight: bold;");
        pane.getChildren().add(lblAnzeige);

        txtAnzeige.setEditable(false);
        txtAnzeige.setLayoutX(20);
        txtAnzeige.setLayoutY(90);
        txtAnzeige.setPrefWidth(270);
        txtAnzeige.setPrefHeight(185);
        pane.getChildren().add(txtAnzeige);

        btnAnzeige.setLayoutX(20);
        btnAnzeige.setLayoutY(290);
        pane.getChildren().add(btnAnzeige);
    }

    private void initListener() {
        btnAnzeige.setOnAction(new EventHandler<ActionEvent>() {
            @Override
            public void handle(ActionEvent e) {
                zeigeStadtfuehrungenAn();
            }
        });
    }

    public void zeigeStadtfuehrungenAn() {
        if (sModel.getStadtfuehrung() != null) {
            txtAnzeige.setText(
                sModel.getStadtfuehrung().gibStadtfuehrungZurueck(' '));
        }
        else {
            zeigeInformationsfensterAn("Bisher wurde keine Stadtfuehrung aufgenommen!");
        }
    }

    public void zeigeInformationsfensterAn(String meldung) {
        new MeldungsfensterAnzeiger(AlertType.INFORMATION,
            "Information", meldung).zeigeMeldungsfensterAn();
    }
}
```

> Eclipse zeigt bei `aControl` eine gelbe Warnung, weil das Feld noch nicht benutzt wird. Das ist in Ordnung. Das Feld bleibt drin, damit alle Fenster gleich aufgebaut sind (MVC, Folie 12).

## Schritt 1.4 – Neues Control: `AnzeigeControl`

Datei: `src/gui/AnzeigeControl.java` (neu). Das Model kommt über `getInstance()`. Damit ist es **dasselbe Objekt** wie im Hauptfenster.

```java
package gui;

import business.StadtfuerungModel;
import javafx.stage.Stage;

public class AnzeigeControl {
    private StadtfuerungModel sModel;
    private AnzeigeView aView;

    public AnzeigeControl(Stage fensterAnzeige) {
        // Singleton: dasselbe Model-Objekt wie im Hauptfenster
        this.sModel = StadtfuerungModel.getInstance();
        this.aView = new AnzeigeView(this.sModel, this, fensterAnzeige);
    }
}
```

## Schritt 1.5 – `Main` öffnet das zweite Fenster

Datei: `src/main/Main.java`

```diff
+import gui.AnzeigeControl;
 import gui.StadtfuerungControl;
 ...
 public void start(Stage primaryStage) {
     new StadtfuerungControl(primaryStage);
+    Stage fensterAnzeige = new Stage();
+    new AnzeigeControl(fensterAnzeige);
 }
```

## Test Singleton

1. `Main` starten. Es öffnen sich zwei Fenster, und das zweite liegt über dem ersten. Zieh es zur Seite.
2. Im Hauptfenster eine Stadtführung eintragen und auf **Eingabe** klicken.
3. Im Fenster „Anzeige von Stadtfuehrungen“ auf **Anzeige** klicken. Es zeigt dieselben Daten.

> Ohne Singleton hätte jedes Control ein eigenes Model. Das zweite Fenster würde dann „Bisher wurde keine Stadtfuehrung aufgenommen!“ melden.

## Fragen aus der Vorlesung (Folie 30)

| Frage | Antwort |
|---|---|
| Warum ein privater Konstruktor und keine nicht-privaten? | Von außen kann niemand `new` aufrufen, nur `getInstance()` erzeugt ein Objekt. So gibt es genau eins. |
| Warum ist `getInstance()` statisch? | Beim ersten Aufruf existiert noch kein Objekt, an dem man eine Methode aufrufen könnte. Man ruft sie über die Klasse auf: `StadtfuerungModel.getInstance()`. |
| Warum ist `theInstance` statisch? | Es gehört zur Klasse und existiert nur einmal. Außerdem darf eine statische Methode nur auf statische Attribute zugreifen. |
| Warum muss ein Singleton nicht `final` sein? | Eine Unterklasse müsste im Konstruktor `super()` aufrufen. Der ist privat, also gibt es einen Compilerfehler. Der private Konstruktor verhindert Unterklassen also schon. |

**Vorteil:** einfach anwendbar. **Nachteile (Folie 33):** In verteilten oder multi-threaded Anwendungen ist die Einmaligkeit schwer zu garantieren. Ein Singleton kann zum Flaschenhals werden, und das Zerstören ist problematisch.

---

# Teil 2: Observer

## Idee

Objekte reagieren automatisch auf die Zustandsänderung eines anderen Objekts (Folie 35). Das Model meldet: „Ich habe mich geändert.“ Alle angemeldeten Beobachter aktualisieren sich daraufhin selbst.

| Rolle im Pattern (Folie 35) | Klasse im Projekt |
|---|---|
| `Observable` (Interface) | `ownUtil.Observable` |
| `Observer` (Interface) | `ownUtil.Observer` |
| `ConcreteObservable` | `business.StadtfuerungModel` |
| `ConcreteObserver` | `gui.StadtfuerungControl` und `gui.AnzeigeControl` |

> `java.util.Observer` und `java.util.Observable` sind seit Java 9 *deprecated* (Folie 38). Deshalb verwenden wir **eigene Interfaces** im Package `ownUtil` (Folie 37).

## Ablauf nach Klick auf „Eingabe“

```mermaid
sequenceDiagram
    participant V as StadtfuerungView
    participant C1 as StadtfuerungControl
    participant M as StadtfuerungModel
    participant C2 as AnzeigeControl
    V->>C1: nehmeStadtfuehrungAuf(s)
    C1->>M: setStadtfuehrung(s)
    M->>M: notifyObservers()
    M->>C1: update()
    C1->>V: zeigeStadtfuehrungenAn()
    M->>C2: update()
    C2->>C2: aView.zeigeStadtfuehrungenAn()
```

In Worten: View → `Control.nehmeStadtfuehrungAuf()` → `Model.setStadtfuehrung()` → `notifyObservers()` → bei **jedem** angemeldeten Control `update()` → die jeweilige View zeigt die Daten an.

## Schritt 2.1 – Interfaces anlegen

Datei: `src/ownUtil/Observable.java` (neu)

```java
package ownUtil;

public interface Observable {
    void addObserver(Observer obs);
    void removeObserver(Observer obs);
    void notifyObservers();
}
```

Datei: `src/ownUtil/Observer.java` (neu)

```java
package ownUtil;

public interface Observer {
    void update();
}
```

## Schritt 2.2 – Model wird Observable

Datei: `src/business/StadtfuerungModel.java`

**a) Imports ergänzen**

```java
import java.util.ArrayList;
import ownUtil.Observable;
import ownUtil.Observer;
```

**b) Interface implementieren und Liste der Beobachter anlegen**

```diff
-public class StadtfuerungModel {
+public class StadtfuerungModel implements Observable {
     private static StadtfuerungModel theInstance = null;
     private Stadtfuehrung stadtfuehrung;
+    private ArrayList<Observer> observers = new ArrayList<>();
```

**c) Die drei Methoden des Interfaces implementieren** (am Ende der Klasse)

```java
@Override
public void addObserver(Observer obs) {
    this.observers.add(obs);
}

@Override
public void removeObserver(Observer obs) {
    this.observers.remove(obs);
}

@Override
public void notifyObservers() {
    for (Observer obs : this.observers) {
        obs.update();
    }
}
```

**d) Nach jeder Datenänderung benachrichtigen.** Die Daten ändern sich an zwei Stellen:

```diff
 public void setStadtfuehrung(Stadtfuehrung stadtfuehrung) {
     this.stadtfuehrung = stadtfuehrung;
+    this.notifyObservers();
 }

 public void leseStadtfuehrungAusDatei(String typ) throws IOException {
     ...
     this.stadtfuehrung = new Stadtfuehrung(...);
+    this.notifyObservers();
 }
```

## Schritt 2.3 – `StadtfuerungControl` wird Observer

Datei: `src/gui/StadtfuerungControl.java`

```diff
+import ownUtil.Observer;

-public class StadtfuerungControl {
+public class StadtfuerungControl implements Observer {
     ...
     public StadtfuerungControl(Stage primaryStage) {
         this.sModel = StadtfuerungModel.getInstance();
         this.sView = new StadtfuerungView(this.sModel, this, primaryStage);
+        // Observer anmelden ...
+        this.sModel.addObserver(this);
+        // ... und beim Schliessen des Fensters wieder abmelden
+        primaryStage.setOnCloseRequest(e -> this.sModel.removeObserver(this));
     }

     public void nehmeStadtfuehrungAuf(Stadtfuehrung s) {
         this.sModel.setStadtfuehrung(s);
-        this.sView.zeigeInformationsfensterAn("Die Stadtfuehrung wurde aufgenommen!");
     }

+    @Override
+    public void update() {
+        this.sView.zeigeStadtfuehrungenAn();
+    }
```

> `e -> this.sModel.removeObserver(this)` ist die Kurzform (Lambda) für einen anonymen `EventHandler<WindowEvent>`. Das ist dasselbe Prinzip wie bei den `setOnAction`-Blöcken in der View.

## Schritt 2.4 – View: Anzeige-Methode öffentlich machen

Datei: `src/gui/StadtfuerungView.java`. Das Control ruft die Methode jetzt aus `update()` auf, deshalb muss sie `public` sein:

```diff
-    private void zeigeStadtfuehrungenAn(){
+    public void zeigeStadtfuehrungenAn(){
```

## Schritt 2.5 – `AnzeigeControl` wird Observer

Datei: `src/gui/AnzeigeControl.java` (Endstand)

```java
package gui;

import business.StadtfuerungModel;
import javafx.stage.Stage;
import ownUtil.Observer;

public class AnzeigeControl implements Observer {
    private StadtfuerungModel sModel;
    private AnzeigeView aView;

    public AnzeigeControl(Stage fensterAnzeige) {
        // Singleton: dasselbe Model-Objekt wie im Hauptfenster
        this.sModel = StadtfuerungModel.getInstance();
        this.aView = new AnzeigeView(this.sModel, this, fensterAnzeige);
        // Observer anmelden ...
        this.sModel.addObserver(this);
        // ... und beim Schliessen des Fensters wieder abmelden
        fensterAnzeige.setOnCloseRequest(e -> this.sModel.removeObserver(this));
    }

    @Override
    public void update() {
        this.aView.zeigeStadtfuehrungenAn();
    }
}
```

## Test Observer

1. `Main` starten und das zweite Fenster zur Seite ziehen.
2. Eine Stadtführung eingeben und auf **Eingabe** klicken. **Beide** Anzeigen füllen sich sofort, ohne Klick auf „Anzeige“.
3. Über **Datei → csv-Import** importieren. Auch hier aktualisieren sich beide Anzeigen.
4. Zum Abmelden: Das Anzeige-Fenster schließen und dann im Hauptfenster etwas Neues eingeben. Das Programm läuft fehlerfrei weiter, nur das Hauptfenster aktualisiert sich.
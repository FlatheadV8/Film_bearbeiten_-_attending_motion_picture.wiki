# Film bearbeiten / attending motion pictures

Mit diesem Skript kann man einen Film bearbeiten, wie zum Beispiel Werbung raus schneiden, das Bildformat ändern, schwarze Ränder entfernen, BluRay ähnlichen AVC-Code erzeugen und andere nützliche Dinge.

Die Dateien müssen alle zusammen in dem gleichen Verzeichnis (z.B. in ~/bin oder /home/bin) liegen.

Dieses Skript ist komplett in "Bash" (und den gängisten Kommandozeilenwerkzeugen) geschrieben worden.
Es wird von mir hauptsächlich auf FreeBSD eingesetzt aber gelegentlich auch auf Ubuntu-Linux.
Ich bin bestrebt den Kode so zu gestalten, dass er auf allen BSD's und allen Linux'en laufen sollte.
Wenn man die entsprechenden Programme installiert, sollte es ggf. auch auf einem Mac laufen.

Seit der Version 1.2.0 kann man hiermit auch Filme erstellen, die auf dem iPad, iPad 2 und iPad mini abgespielt werden können. Hierfür ist nur der Parameter "-profil ipad" nötig.


## beispielhafte Parameterkombinationen

Wenn das Format des Ausgabefilmes mit „-idar“ verändert wird, dann muss es Verzerrungen geben. Diese -i…-Optionen sollen die Eigenschaften des Eingabefilmes überschreiben, damit man defekte Filme, bei denen z.B. die Kreise nicht „rund“ sind wieder reparieren kann.
Wenn man aber die Option „-odar“ verwendet, darf nichts verzerrt werden! In diesem Fall sollen nur „schwarze Balken“ (entweder oben und unten oder links und rechts) an das Bild angefühgt werden. Diese -o…-Optionen sollen die Eigenschaften des Ausgabefilmes verändern.
Die Option „-std“ formt die Bildpunkte in ein quadratischen Format um, das ist der Blu-Ray-Standard. Verzerrungen darf es im Bild dadurch aber nicht geben.

### Beispiele

    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus Test.mpeg
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus Test.mpeg -std
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC0 -std -skal 640x480
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC1 -std -skal 720x512
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC2 -std -odar 4/3 -crop 202,200,0,2
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC3 -std -odar 16/9 -crop 202,200,0,2
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC4 -std -crop 202,200,0,2
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC5 -std -skal 720x512 -crop 202,200,0,2
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC6 -skal 640x480
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC7 -skal 720x512
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC8 -odar 4/3 -crop 202,200,0,2
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC9 -odar 16/9 -crop 202,200,0,2
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC10 -crop 202,200,0,2
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC11 -skal 720x512 -crop 202,200,0,2
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC12 -progress -quad -skal 214x120 -anr 1,7
    /home/bin/film_bearbeiten.sh -rein Test.mkv -raus CCC13 -profil ipad

Beim Einsatz der CROP-Option möchte man am Ende nur einen Ausschnitt vom Gesamtbild erhalten. Meistens setzt man diese Option ein, um lästige schwarze Streifen vom Bildrand zu entfernen.
Die CROP-Parameter sind wie folgt zu verstehen. Es handelt sich um 4 Zahlen mit folgender Bedeutung:

    1. Zahl: Breite des Bildausschnittes
    2. Zahl: Höhe des Bildausschnittes
    3. Zahl: Abstand des Bildausschnittes zum linken Rand des Gesamtbildes
    4. Zahl: Abstand des Bildausschnittes zum oberen Rand des Gesamtbildes

Hier ein anderes Beispiel. Es handelt sich um einen Film, der im 16/9-Format vorliegt und bei dem die Kreise in der weise breit gezogen sind, dass man sie nur dann als runde Kreise erkennen würde, wenn man den Film im 13,5/9-Format abgespielen würde. Eine funktionierende Kommandozeile, mit der man ein Bild im 4/3- oder 16/9-Format erhält bei dem am Ende die Kreise wieder rund sind, ist hier zu sehen:

    /home/bin/film_bearbeiten.sh -rein roher_film.avi -raus feriger_film -schnitt 159.5-269 -idar 27/18 -std
    /home/bin/film_bearbeiten.sh -rein roher_film.avi -raus feriger_film -schnitt '159.5-269 287-399' -std
    /home/bin/film_bearbeiten.sh -rein film02.mpg -profil em880

Noch gibt es möglicherweise ein paar Rechenfehler, bei der Bildformatsberechnung. Deshalb kann es sein, dass in einigen Fällen die Kreise beim Ergebnis nicht immer rund geblieben sind, dann muss man etwas genauere Angaben bei der Eingabe machen (z.B.: „-idar“, „-ipar“, „-odar“, „-opar“). Das wird aber in späteren Versionen ausgebessert.

    ================================================================================
    
    /home/bin/film_bearbeiten.sh -hilfe
    
    --------------------------------------------------------------------------
    
    VERSION="v2016031400"
    
    HILFE:
            -h
            -hilfe
    
    hiermit kann die INPUT-Bildbreite (i -> in), die im Video steht überschrieben werden
            -ibreit
    
    hiermit kann die INPUT-Bildhöhe (i -> in), die im Video steht überschrieben werden
            -ihoch
    
    hiermit kann das INPUT-Seitenverhaeltnis eines Bildpunktes überschrieben werden;
    INPUT-Parameter; die sind erforderlich, wenn die Filme falsche Meta-Daten enthalten
        das Seitenformat der Bildpunkte der Quelle (PAR/SAR) - VIDEOPixel:
            -ipar 1         (die Quelldatei enthaelt quadratische Bildpunkte)
            -ipar ntsc      (720x480 wird so dargestellt wie 640x480 - 8/9)
            -ipar pal       (720x576 wird so dargestellt wie 768x576 - 16/15)
            -ipar dvb       (720x576 wird so dargestellt wie 1024x576 - 64/45)
            -ipar 8/9       (als Bruch angeben - NTSC-Pixel)
            -ipar 16/15     (als Bruch angeben - PAL-Pixel)
            -ipar 64/45     (als Bruch angeben - DVD-Pixel)
            -ipar 0.8888889 (als Fliesskommazahl angeben - NTSC-Pixel)
            -ipar 1.0666667 (als Fliesskommazahl angeben - PAL-Pixel)
            -ipar 1.4222222 (als Fliesskommazahl angeben - DVD-Pixel)
    
    hiermit kann das INPUT-Seitenverhaeltnis des Bildes ueberschrieben werden
            -idar
    
    hiermit kann die INPUT-Bildwiederholrate, die im Video steht ueberschrieben werden
            -ifps
    
    INPUT-Bildformat vor der Verarbeitung skalieren, das kann sehr gut zum entzerren verwendet werden
            -iskal 736x552
    
    Ausgabe-Bild auf diesen Wert scalieren
            -skal 640x512
    
    die beiden Parameter -odar und -opar schließen sich gegenseitig aus
    Ausgabe-Aspect;
    OUTPUT-Seitenverhaeltnis des gesamten Bildes für den Ausgabefilm (o -> out) festlegen
            -odar 4/3
            -odar 16/9
    
    OUTPUT-Seitenverhaeltnis des gesamten Bildes vom Ausgabefilm (o -> out) festlegen
    die beiden Parameter -odar und -opar schließen sich gegenseitig aus;
    die sind erforderlich, wenn die Geometrie des Bildes verändert werden soll
        das Seitenformat der Bildpunkte der Ausgabe (PAR/SAR) - VIDEOPixel:
            -opar 1         (die Ausgabe wird quadratische Bildpunkte haben)
            -opar ntsc      (720x480 wird so dargestellt wie 640x480 - 8/9)
            -opar pal       (720x576 wird so dargestellt wie 768x576 - 16/15)
            -opar dvb       (720x576 wird so dargestellt wie 1024x576 - 64/45)
            -opar 8/9       (als Bruch angeben - NTSC-Pixel)
            -opar 16/15     (als Bruch angeben - PAL-Pixel)
            -opar 64/45     (als Bruch angeben - DVD-Pixel)
            -opar 0.8888889 (als Fliesskommazahl angeben - NTSC-Pixel)
            -opar 1.0666666 (als Fliesskommazahl angeben - PAL-Pixel)
            -opar 1.4222222 (als Fliesskommazahl angeben - DVD-Pixel)
    
    diese OUTPUT-Anzahl von Bildern pro Sekunde soll das Ergebnis haben
            -ofps 25
    
    mit schwarzen Balken zu einem Standardformat von 4/3 oder 16/9 erweitern (nur fuer AVC/x264)
            -autoformat
    
    die Ausgabe wird quadratische Bildpunkte haben
            -quad
    
    Sammlung der Parameter: -autoformat -progress -quad
            -std
    
    Sammlung der Parameter: -autoformat -progress -quad -ipar pal
            -stdtv
    
    die Audio-Spur-Nummer: 1 fuer die erste Spur (auch mehrere kommasepariert möglich)
            -anr 3
    
    Anzahl der Audio-Kanäle: "2" fuer Stereo
            -akanal 2
    
    Nummer der gewünschten Untertitel-Spur (1 fuer die erste Spur)
            -unter 2
    
    automatische Längenanpassung durch Audio-stretch aktivieren (nur für AVC/x264)
            -syncstretch
    
    Tonqualität manuell setzen: 0-10 (Standard ist 5, nur für AVC/x264)
            -aqual 7
    
    hiermit kann man die schwarzen Balken aus dem Bild entfernen
        z.B. links und rechts keine und jeweils oben und unten 72 Bildpunkte entfernen: 720x576 -> 720x432
            -crop 720:432:0:72
        z.B. links und rechts jeweils 8 Bildpunkte, oben 54 und unten 60 Bildpunkte entfernen: 720x576 -> 704x462
            -crop 704:462:8:72
        z.B. links und rechts jeweils 8 Bildpunkte und jeweils oben und unten 72 Bildpunkte entfernen: 720x576 -> 704x432
            -crop 704:432:8:72
        z.B. links und rechts jeweils 12 Bildpunkte, oben 72 und unten 76 Bildpunkte entfernen: 720x576 -> 704x428
            -crop 704:428:4:76
        z.B. links und rechts jeweils 8 Bildpunkte und jeweils oben und unten 118 Bildpunkte entfernen: 720x576 -> 704x340
            -crop 704:340:8:118
        z.B. links und rechts jeweils 8 Bildpunkte und jeweils oben und unten 70 Bildpunkte entfernen: 720x480 -> 704x340
            -crop 704:340:8:70
        z.B. links und rechts keine und jeweils oben und unten 96 Bildpunkte entfernen: 640x480 -> 640x288
            -crop 640:288:0:96
    
    Deinterlacing; hiermit wird ein Bild mit Zeilensprungverfahren in ein progressives Bild interpoliert
            -progress
    
    hiermit wird der Codec für die Tonspur festgelegt
            -acodec orig
            -acodec original
            -acodec cp
            -acodec copy
            -acodec kopie
            -acodec wave
            -acodec wav
            -acodec mp2
            -acodec mp3
            -acodec ac3
            -acodec aac
            -acodec faac
            -acodec libfaac
            -acodec ogg
    
    Verzögerung der transcodierten Tonspur(en) in ms (nur für AVC/x264)
    ein um 1300ms (1,3 Sekunden) verzögertes einsätzen der transcodierten Tonspur:
            -dtton 1300
    
    verzögertes einsetzen der Video-Spur (nur für AVC/x264)
    ein um 300ms (0,3 Sekunden) verzögertes einsätzen der Video-Spur:
            -dvideo 300
    
    hiermit wird aus einem Farbfilm ein Schwarz-Weiß-Film
            -sw
    
    diese Abschnitte aus dem Film sollen erhalten bleiben, Angaben in Sekunden Spielzeit des Originals
            -schnitt '105-1250 1578.5-2498.3'
    
    die Einzelabschnitte aus dem Film sollen erhalten bleiben, Angaben in Sekunden Spielzeit des Originals
            -testschnitt
    
    CPU-Kerne zum berechnen; mehr -> schneller; weniger -> bessere Qualität (mögliche Werte: 1-16)
            -kerne 4
    
    automatische Laufzeitsyncronisation zw. Audio- und Video-Spur durch MKV-Container-Parameter aktivieren (nur für AVC/x264)
            -syncmkv
    
    der Film wird direkt in einem Arbeitsschritt transkodiert, ohne Schnittfunktion;
    es ist schnell, und die Ausgabe ist nicht AVCHD- bzw. BluRay-konform;
    es kann nur ein einziges zusammenhängendes Stück rausgeschnitten werden, mit dieser Option ist nur das möglich, was FFmpeg in einem einzigen Durchlauf kann
            -direkt
    
    mögliche Werte: 3gp sp3 sp3l3 em880 ipad aspl3 aspl4 aspl5 dx50 avc x264 xmp3 xogg
            -profil 3gp          MPEG-4 / 3GPP Media Release 4 (3gp4) / BaseLine@1.0 (H.263, qcif) / Advanced Audio Codec (AAC, 24KHz, 64Kbps)
            -profil sp3              (Video-Codec: DivX 4 / Audio-Codec: MP2)
            -profil sp3l3            (Video-Codec: DivX 4 / Audio-Codec: MP2)
            -profil em880            (Video-Codec: DivX 4 / Audio-Codec: MP2)
            -profil ipad             (Video-Codec: x264 / Audio-Codec: AAC / Container: mp4)
            -profil aspl3            (Video-Codec: DivX 4 / Audio-Codec: MP3)
            -profil aspl4            (Video-Codec: DivX 4 / Audio-Codec: MP3)
            -profil aspl5            (Video-Codec: DivX 5 / Audio-Codec: MP3)
            -profil dx50             (Video-Codec: DivX 5 / Audio-Codec: MP3)
            -profil avc              (synonym für x264; das ist der Standard, wenn kein Profil angegeben wird)
            -profil x264             (Video-Codec: x264 / Audio-Codec: AAC)
            -profil xmp3             (Video-Codec: x264 / Audio-Codec: MP3)
            -profil xogg             (Video-Codec: x264 / Audio-Codec: OGG)
    
    mögliche Werte: sqcif qcif qvga cif vga 4cif
            -bildformat sqcif        (-skal 128x96)
            -bildformat qcif         (-skal 176x144) / 176x144 [PAR 16:11 DAR 16:9]
            -bildformat qvga         (-skal 320x240)
            -bildformat cif          (-skal 352x288)
            -bildformat vga          (-skal 640x480)
            -bildformat 4cif         (-skal 704x576)
    
    Wert für die Rauschunterdrückung
            -entrauschen 100
    
    Test-Modus zum schnelleren ermitteln der CROP_PARAMETER-Werte;
    ist nur zum schnelleren manuellen ermitteln der Crop-Werte, optimierende Parameter werden ignoriert;
    macht nur zusammen mit '-crop' Sinn!
            -testcrop -crop 720:432:0:72
    
    Bildqualität manuell setzen: 0-10 (Standard ist 7, nur für AVC/x264)
            -vqual 5
    
    Name der Quell-Video-Datei
            -rein Alf.mpg
    
    Name des Ausgabefilm bzw. Zielvideos (ohne Endung)
            -raus Alf_der_Ausserirdische
    
    #------------------------------------------------------------------------------#
    
    Es muss mindestens dieser Parameter gesetzt werden:
        film_bearbeiten.sh -rein film03.mpg
    
    weitere Beispiele:
        film_bearbeiten.sh -rein film02.mpg -crop 720:432:0:72 -raus test01 -testcrop
        film_bearbeiten.sh -rein film02.mpg -crop 720:432:0:72
        film_bearbeiten.sh -rein film01.mpg -crop 720:432:0:72 -skal 320x288 -idar 16/9 -ofps 20
        film_bearbeiten.sh -rein film01.mpg -crop 720:432:0:72 -skal 320x240 -progress -ipar pal
    
    MPEG 4 Part 10 (x264 / AAC); es muss kein Profil angegeben werden:
        film_bearbeiten.sh -rein film02.mpg
    
    MPEG 4 Part 10 (x264 / MP3):
        film_bearbeiten.sh -rein film02.mpg -profil xmp3
    
    MPEG 4 Part 10 (x264 / OGG):
        film_bearbeiten.sh -rein film02.mpg -profil xogg
    
    MPEG 4 Part 2 (DivX 5 - kompatibel):
        film_bearbeiten.sh -rein film02.mpg -profil dx50
    
    simple profile at level 3 (allgemein für MiniPlayer):
        film_bearbeiten.sh -rein film02.mpg -profil sp3l3
    
    fuer einen MiniPlayer 'entryx EM880RB' (Xvid):
        film_bearbeiten.sh -rein film02.mpg -profil em880

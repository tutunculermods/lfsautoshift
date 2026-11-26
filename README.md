==============================================================
  LFS AutoShift 1.1
  Automatic gearbox for Live for Speed  -  D / S / M / N / R
==============================================================

  [ ENGLISH ]   [ PORTUGUÊS ]   [ TÜRKÇE ]   (scroll down)


--------------------------------------------------------------
  ENGLISH
--------------------------------------------------------------

A real automatic gearbox for LFS, inspired by BeamNG.drive.
Unlike LFS's own "Auto gears" (which always shifts near the
redline), AutoShift shifts according to how hard you press the
throttle.

FEATURES
  D  Drive  - relaxed: shifts early with light throttle, later
              the more you press. Kickdown when you floor it.
  S  Sport  - shifts high, holds the gear when you lift off,
              downshifts hard under braking.
  M  Manual - only you shift.
  N / R     - neutral / reverse (only while (almost) stopped).
  Paddles   - in D or S your shift paddles/keys still work: the
              box goes manual for a few seconds, then back to auto.
  Learns each car by itself (shift point, gear ratios, top gear).
  Works with official cars and mods. Wheel, gamepad or keyboard.

REQUIREMENTS
  Windows 10/11 64-bit, LFS 0.7F or newer. Nothing else to install.

SETUP (once)
  1. Nothing to edit in cfg.txt: AutoShift asks LFS for its data
     over InSim on a private port of its own, so it never clashes
     with other OutGauge apps (dashboards, launchers...).
  2. In LFS: Options > Controls
         Gearshift    : Sequential
         Auto gears   : OFF   (AutoShift does the shifting)
         Auto clutch  : ON
         Shift up / Shift down : must have a KEYBOARD key each
     WHEEL / GAMEPAD USERS: keep your paddles, but ALSO assign a
     keyboard key to Shift up and Shift down (LFS allows both).
     AutoShift shifts by pressing those keyboard keys.
  3. Messages language in config.json: "Language": "en"  (en / pt / tr)

USE
  1. In LFS type in chat:   /insim 29999
  2. Start LfsAutoShift.exe and keep its window open.
  3. Drive. Bottom right shows e.g.  [D3]  R N D S M
  4. Change mode with chat commands:
         /o d   drive        /o s   sport      /o m   manual
         /o n   neutral      /o r   reverse
         /o off / /o on      turn the automatic off / on
         /o hud              hide / show the gear display
         /o learnkeys        learn your shift keys (see FIRST RUN)
         /o keytest          check the shift keys (car stopped)
         /o reset            forget what was learned for this car
     Tip: put these commands on keys in LFS (Options > Messages).

FIRST RUN
  - Type /o learnkeys, then shift UP once and DOWN once using the
    KEYBOARD keys (not the paddles). AutoShift saves your keys.
    Controller/wheel buttons are NOT learned here - that's normal:
    they keep working as paddles without any setup. AutoShift can
    only shift with keyboard keys, so it needs those.
    (You can also write them yourself in config.json:
     "ShiftUpKey" / "ShiftDownKey". Letters and numbers only.)
  - Stop the car and type /o keytest. Don't touch anything for
    ~8 s. A line must say "UP OK  DOWN OK".
  - With each new car, do one full-throttle pull in 1st/2nd:
    AutoShift learns the shift point from the rev limiter.

GOOD TO KNOW
  - Keys are only pressed while the LFS window is in front, so
    nothing is ever typed into other programs.
  - If LFS "Auto gears" is ON, AutoShift pauses itself and the
    display shows LFS!
  - Every shift is written to autoshift.log (useful for bug reports).
  - Updates itself: at start it checks GitHub for a new version and
    downloads it; the new version runs the next time you open it.
    Your config.json and learned data are kept.
    (Turn off with "AutoUpdate": false in config.json.)

TROUBLESHOOTING
  "Gear keys not responding" -> run /o learnkeys again (the keys
      must be the keyboard keys set in LFS).
      IMPORTANT: LFS keeps SEPARATE keys for each control type
      (keyboard/mouse vs wheel/joystick). If you switch control
      type, run /o learnkeys again - or assign the same shift keys
      in both control types.
  "No OutGauge data"         -> rare. Fallback: close LFS, set in
      cfg.txt  OutGauge Mode 1 / Delay 1 / IP 127.0.0.1 / Port 30000
      (only if no other app uses port 30000).
  Nothing happens at all     -> did you type /insim 29999 ?


--------------------------------------------------------------
  PORTUGUÊS
--------------------------------------------------------------

Um câmbio automático de verdade para o LFS, inspirado no
BeamNG.drive. Diferente do "Auto gears" do LFS (que sempre troca
perto do corte), o AutoShift troca conforme o quanto você acelera.

RECURSOS
  D  Drive  - tranquilo: troca cedo com pouco acelerador, mais
              tarde quanto mais você pisa. Kickdown ao pisar fundo.
  S  Sport  - troca em giro alto, segura a marcha quando você
              tira o pé, reduz forte na frenagem.
  M  Manual - só você troca.
  N / R     - neutro / ré (só com o carro (quase) parado).
  Borboletas - em D ou S as borboletas/teclas continuam
              funcionando: vira manual por alguns segundos e
              depois volta sozinho para o automático.
  Aprende cada carro sozinho (giro de troca, relações, última marcha).
  Funciona com carros oficiais e mods. Volante, controle ou teclado.

REQUISITOS
  Windows 10/11 64 bits, LFS 0.7F ou mais novo. Não precisa instalar nada.

INSTALAÇÃO (uma vez só)
  1. Não precisa mexer no cfg.txt: o AutoShift pede os dados ao LFS
     pelo InSim numa porta própria, então nunca conflita com outros
     apps de OutGauge (painéis, launchers...).
  2. No LFS: Options > Controls
         Gearshift    : Sequential
         Auto gears   : DESLIGADO  (quem troca é o AutoShift)
         Auto clutch  : LIGADO
         Shift up / Shift down : precisa ter uma TECLA DO TECLADO em cada
     QUEM USA VOLANTE / CONTROLE: mantenha as borboletas, mas
     coloque TAMBÉM uma tecla do teclado em Shift up e Shift down
     (o LFS aceita os dois). O AutoShift troca apertando essas teclas.
  3. Idioma das mensagens no config.json: "Language": "pt"

USO
  1. No LFS digite no chat:   /insim 29999
  2. Abra o LfsAutoShift.exe e deixe a janela aberta.
  3. Dirija. No canto inferior direito aparece  [D3]  R N D S M
  4. Troque o modo pelo chat:
         /o d   drive        /o s   sport      /o m   manual
         /o n   neutro       /o r   ré
         /o off / /o on      desliga / liga o automático
         /o hud              esconde / mostra o indicador de marcha
         /o learnkeys        aprende suas teclas de marcha (veja PRIMEIRA VEZ)
         /o keytest          testa as teclas (carro parado)
         /o reset            esquece o que aprendeu deste carro
     Dica: coloque esses comandos em teclas no LFS (Options > Messages).

PRIMEIRA VEZ
  - Digite /o learnkeys, depois suba UMA marcha e desça UMA marcha
    pelas teclas do TECLADO (não pelas borboletas). O AutoShift
    salva suas teclas. Botões do controle/volante NÃO são
    aprendidos aqui - é normal: eles continuam funcionando como
    borboletas sem configurar nada. O AutoShift só consegue trocar
    pelas teclas do teclado, por isso precisa delas. (Ou escreva no config.json:
    "ShiftUpKey" / "ShiftDownKey". Só letras e números.)
  - Pare o carro e digite /o keytest. Não toque em nada por ~8 s.
    Deve aparecer "UP OK  DOWN OK" em alguma linha.
  - Com cada carro novo, acelere fundo uma vez em 1ª/2ª:
    o AutoShift aprende o giro de troca pelo corte.

BOM SABER
  - As teclas só são apertadas com a janela do LFS na frente,
    nada é digitado em outros programas.
  - Se o "Auto gears" do LFS estiver LIGADO, o AutoShift pausa e
    a tela mostra LFS!
  - Toda troca fica registrada no autoshift.log.
  - Atualiza sozinho: ao abrir, procura versão nova no GitHub e
    baixa; a versão nova roda na próxima vez que você abrir.
    Seu config.json e o que foi aprendido são mantidos.
    (Para desligar: "AutoUpdate": false no config.json.)

PROBLEMAS
  "Gear keys not responding" -> rode /o learnkeys de novo (precisam
      ser as teclas do teclado configuradas no LFS).
      IMPORTANTE: o LFS guarda teclas SEPARADAS para cada tipo de
      controle (teclado/mouse ou volante/joystick). Se trocar o tipo
      de controle, rode /o learnkeys de novo - ou coloque as mesmas
      teclas de marcha nos dois tipos.
  "No OutGauge data"         -> raro. Alternativa: feche o LFS e no
      cfg.txt deixe  OutGauge Mode 1 / Delay 1 / IP 127.0.0.1 / Port 30000
      (só se nenhum outro app usar a porta 30000).
  Não acontece nada          -> digitou /insim 29999 ?


--------------------------------------------------------------
  TÜRKÇE
--------------------------------------------------------------

LFS için BeamNG.drive'dan esinlenmiş gerçek bir otomatik
şanzıman. LFS'nin kendi "Auto gears" ayarı vitesi hep kırmızı
çizgiye yakın atar; AutoShift ise gaza ne kadar bastığına göre atar.

ÖZELLİKLER
  D  Drive  - rahat: hafif gazda erken, gaza bastıkça daha geç
              vites atar. Gazı köklersen kickdown yapar.
  S  Sport  - yüksek devirde atar, ayağı çekince vitesi tutar,
              frende sert vites küçültür.
  M  Manuel - vitesi sadece sen değiştirirsin.
  N / R     - boş / geri (sadece araç (neredeyse) dururken).
  Pedallar  - D veya S'de vites pedalları/tuşları çalışmaya devam
              eder: birkaç saniye manuele geçer, sonra kendiliğinden
              otomatiğe döner.
  Her aracı kendisi öğrenir (vites devri, vites oranları, son vites).
  Orijinal araçlar ve modlarla çalışır. Direksiyon, kol veya klavye.

GEREKSİNİMLER
  Windows 10/11 64 bit, LFS 0.7F veya üstü. Başka kurulum gerekmez.

KURULUM (bir kere)
  1. cfg.txt'de bir şey değiştirmene gerek yok: AutoShift verileri
     InSim üzerinden kendine ait ayrı bir porttan ister, bu yüzden
     başka OutGauge uygulamalarıyla (gösterge, launcher...) çakışmaz.
  2. LFS'de: Options > Controls
         Gearshift    : Sequential
         Auto gears   : KAPALI  (vitesi AutoShift atar)
         Auto clutch  : AÇIK
         Shift up / Shift down : her birine bir KLAVYE tuşu atanmalı
     DİREKSİYON / KOL KULLANANLAR: pedalların kalsın, ama Shift up
     ve Shift down'a AYRICA bir klavye tuşu ata (LFS ikisine de
     izin verir). AutoShift vitesi bu klavye tuşlarına basarak atar.
  3. config.json'da mesaj dili: "Language": "tr"

KULLANIM
  1. LFS'de chat'e yaz:   /insim 29999
  2. LfsAutoShift.exe'yi aç, penceresi açık kalsın.
  3. Sür. Sağ altta  [D3]  R N D S M  görünür.
  4. Modu chat komutlarıyla değiştir:
         /o d   drive        /o s   sport      /o m   manuel
         /o n   boş          /o r   geri
         /o off / /o on      otomatiği kapat / aç
         /o hud              vites göstergesini gizle / göster
         /o learnkeys        vites tuşlarını öğret (İLK ÇALIŞTIRMA'ya bak)
         /o keytest          vites tuşlarını test et (araç dururken)
         /o reset            bu araç için öğrenilenleri sil
     İpucu: bu komutları LFS'de tuşlara ata (Options > Messages).

İLK ÇALIŞTIRMA
  - /o learnkeys yaz, sonra KLAVYE tuşlarıyla (pedalla değil) BİR kez
    vites büyüt, BİR kez küçült. AutoShift tuşlarını kaydeder.
    Kol/direksiyon tuşları burada ÖĞRENİLMEZ, bu normal: onlar hiç
    ayar gerekmeden pedal gibi çalışmaya devam eder. AutoShift
    vitesi sadece klavye tuşlarıyla atabildiği için onlara ihtiyaç duyar.
    (İstersen config.json'a kendin de yazabilirsin:
    "ShiftUpKey" / "ShiftDownKey". Sadece harf ve rakam.)
  - Aracı durdur ve /o keytest yaz. ~8 sn hiçbir şeye dokunma.
    Bir satırda "UP OK  DOWN OK" yazmalı.
  - Her yeni araçla 1./2. viteste bir kez tam gaz çek:
    AutoShift vites devrini devir sınırlayıcıdan öğrenir.

BİLMEKTE FAYDA VAR
  - Tuşlara sadece LFS penceresi öndeyken basılır, başka
    programlara asla bir şey yazılmaz.
  - LFS "Auto gears" AÇIKSA AutoShift kendini bekletir ve
    ekranda LFS! yazar.
  - Her vites değişimi autoshift.log dosyasına yazılır.
  - Kendini günceller: açılışta GitHub'da yeni sürüm var mı bakar ve
    indirir; yeni sürüm bir sonraki açılışta çalışır.
    config.json ve öğrenilen veriler korunur.
    (Kapatmak için config.json'da "AutoUpdate": false yap.)

SORUN GİDERME
  "Gear keys not responding" -> /o learnkeys'i tekrar çalıştır
      (LFS'de atanmış klavye tuşları olmalı).
      ÖNEMLİ: LFS her kontrol tipi (klavye/fare ya da direksiyon/kol)
      için tuşları AYRI tutar. Kontrol tipini değiştirirsen
      /o learnkeys'i tekrar çalıştır - ya da iki kontrol tipine de
      aynı vites tuşlarını ata.
  "No OutGauge data"         -> nadiren olur. Yedek yol: LFS'yi kapat,
      cfg.txt'de  OutGauge Mode 1 / Delay 1 / IP 127.0.0.1 / Port 30000
      yap (sadece 30000 portunu başka uygulama kullanmıyorsa).
  Hiçbir şey olmuyor         -> /insim 29999 yazdın mı?

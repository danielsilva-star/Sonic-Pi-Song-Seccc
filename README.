# Sonic-Pi-Song-Seccc
use_bpm 120
use_synth :piano
define :hino_notes do
  use_bpm 120
  use_synth :piano
  #m1
  sleep 1
  play :g3
  sleep 0.5
  play :g3
  sleep 0.5
  #m2
  play :a3
  sleep 1
  play :a3
  sleep 0.5
  play :a3
  sleep 0.5
  #array starts here :
  use_synth :piano
  notes_song = [:b3, :a3, :b3, :c4, :g3, :g3, :g3, :g3, :g3, :g3, :g3, :a3, :b3, :c4]
  sleeptime_song = [1, 0.5, 0.5, 0.5, 0.33, 0.33, 0.33, 1, 0.5, 0.5, 1, 0.5, 0.5, 2]
  
  
  x = 0  #start at 0
  14.times do
    play notes_song[x]
    sleep sleeptime_song [x]
    x = x + 1  #get bigger by 1 each loop
  end
  #m8
  play :es4
  sleep 2
  play :e4
  sleep 2
  #m9
  sleep 1
  play :b3
  sleep 0.5
  #m10
  sleep 1.5
  play :b3
  sleep 0.5
  #m11
  play :a3
  sleep 1
  play :g3
  sleep 0.5
  play :b3
  sleep 0.5
  #m12
  play :a3
  sleep 1
  play :a3
  sleep 1
  #m13
  sleep 1
  play :a3
  sleep 0.5
  play :a3
  sleep 0.5
  #m14
  play :a3
  sleep 1
  play :b3
  sleep 0.5
  sleep 0.5
  #m15
  play :cs4
  sleep 0.5
  play :d4
  sleep 0.5
  play :e4
  sleep 0.5
  #m16
  play :g4
  sleep 1
  play :f4
  sleep 1
  #m17
  sleep 1
  play :f4
  sleep 0.5
  play :e4
  sleep 0.5
  #m18
  play :g4
  sleep 1
  play :f4
  sleep 0.5
  play :d4
  sleep 0.5
  #
  play :b3
  sleep 1
  play :a3
  sleep 1
  play :g3
  #
  play :e4
  sleep 1
  play :d4
  sleep 1
end


# 1. Toca o sample sozinho
sample "C:/Users/daniel_silva/Downloads/Palmeiras_Wedding March (Slowed)333.mp3"

# 2. Espera o tempo necessário (ajuste conforme a duração do arquivo)
sleep 46

# 3. Inicia o loop com Fade-in
:minha_opera
# O with_fx :level controla o volume do que está dentro dele
with_fx :level, amp: 0, amp_slide: 8 do |vol|
  # amp: 0 (começa mudo)
  # amp_slide: 8 (leva 8 batidas para subir o som)
  
  control vol, amp: 1 # Comando que inicia a subida do volume
  
  2.times do
    hino_notes
  end
  
  sleep 2
  
  1.times do :sample_yay
    sample :vinyl_backspin
    sleep 0.5
  end
  
  sleep 1
  
  sample "C:/Users/daniel_silva/Downloads/TemQueRespeitarManeee Funk do Palmeiras (MC Fandangos).mp3"
  
  sleep 2.5
  
  
  sample "C:/Users/daniel_silva/Downloads/Mc Kekel - Partiu real.033333 (Base Instrumental).mp3"
  
end


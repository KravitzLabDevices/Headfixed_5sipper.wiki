# Arduino Codes and Implementations

## lick_timer.h
Implements millis() and some kind of low/high touch sensor to time licks. After instatiating with lick_timer.boot(), the lick_timer can be started (.start()), stopped (.stop()), and probed for current information (.get_licks()). The timer will only 'forget' its stored information when restarted. 


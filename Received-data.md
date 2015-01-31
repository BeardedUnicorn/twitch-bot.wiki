### op add
    :jtv MODE #secretobsession +o wbmbot

### on connect
    :wbmbot.tmi.twitch.tv 353 wbmbot = #secretobsession :wbmbot
    :wbmbot.tmi.twitch.tv 366 wbmbot #secretobsession :End of /NAMES list
    :secretobsession!secretobsession@secretobsession.tmi.twitch.tv JOIN #secretobsession
    :moobot!moobot@moobot.tmi.twitch.tv JOIN #secretobsession
    :jtv MODE #secretobsession +o secretobsession
    :jtv MODE #secretobsession +o wbmbot

### message in channel
    :secretobsession!secretobsession@secretobsession.tmi.twitch.tv PRIVMSG #secretobsession :test

### keep-alive
    PING :tmi.twitch.tv

### message in channel
    :secretobsession!secretobsession@secretobsession.tmi.twitch.tv PRIVMSG #secretobsession :test2

### part received ~30-60sec later
    :secretobsession!secretobsession@secretobsession.tmi.twitch.tv PART #secretobsession
    :jtv MODE #secretobsession -o secretobsession

### join received ~60 sec later 
    :secretobsession!secretobsession@secretobsession.tmi.twitch.tv JOIN #secretobsession
    :jtv MODE #secretobsession +o secretobsession
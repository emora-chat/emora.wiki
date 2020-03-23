**Code:**
**Sounds.py**

```python
import random

# USAGE:
# from Sounds import Sounds
# foo = Sounds()
# foo.awesome			# returns specific awesome
# foo.positive_exclamations	# returns random positive exclamation
# foo.accronym("FBI")		# returns ssml for accronyms

# POSITIVE EXCLAMATIONS
_awesome = '<say-as interpret-as="interjection">Awesome!</say-as>'
# _great = '<say-as interpret-as="interjection">Great!</say-as>'
_cool = '<say-as interpret-as="interjection">Cool!</say-as>'
_no_way = '<say-as interpret-as="interjection">No way!</say-as>'
_super = '<say-as interpret-as="interjection">Super!</say-as>'
_great = '<say-as interpret-as="interjection">Great</say-as>'

# SUPRISE
_wow = '<say-as interpret-as="interjection">Wow!</say-as>'
_oh_my = '<say-as interpret-as="interjection">Oh my!</say-as>'
_jeepers = '<say-as interpret-as="interjection">Jeepers!</say-as>'
_wowza = '<say-as interpret-as="interjection">Wowza!</say-as>'
_wowzer = '<say-as interpret-as="interjection">Wowzer!</say-as>'

# CELEBRATION
_hurray = '<say-as interpret-as="interjection">Hurray!</say-as>'
_hurrah = '<say-as interpret-as="interjection">Hurrah!</say-as>'

# CORRECT (compliment)
_bingo = '<say-as interpret-as="interjection">Bingo!</say-as>'
_bravo = '<say-as interpret-as="interjection">Bravo!</say-as>'
_way_to_go = '<say-as interpret-as="interjection">Way to go!</say-as>'
_well_done = '<say-as interpret-as="interjection">Well done!</say-as>'

# REQUEST
_all_righty = '<say-as interpret-as="interjection">All righty!</say-as>'
_as_you_wish = '<say-as interpret-as="interjection">As you wish!</say-as>'


# SAD
_aw_man = '<say-as interpret-as="interjection">Aw man</say-as>'
_aw = '<say-as interpret-as="interjection">Aw</say-as>,'
# _darn = '<say-as interpret-as="interjection">Darn!</say-as>'
_oh_boy = '<say-as interpret-as="interjection">Oh boy</say-as>'


#accomplishment
_whew = '<say-as interpret-as="interjection">whew!</say-as>'
_phew = '<say-as interpret-as="interjection">phew!</say-as>'


_oohlala = '<say-as interpret-as="interjection">ooh la la!</say-as>'
_voila = '<say-as interpret-as="interjection">voila!</say-as>'


# ACKNOWLEDGE
_gotcha = '<say-as interpret-as="interjection">Gotcha</say-as>'
_you_bet = '<say-as interpret-as="interjection">You bet</say-as>'
_uh_huh = '<say-as interpret-as="interjection">uh huh</say-as>'
_well_well='<say-as interpret-as="interjection">well well</say-as>'

# INSULTED
_ouch = '<say-as interpret-as="interjection">Ouch.</say-as>'
_oy = '<say-as interpret-as="interjection">Oy!</say-as>'
_ow = '<say-as interpret-as="interjection">Ow.</say-as>'
_ahem = '<say-as interpret-as="interjection">ahem</say-as>,'


# OTHER
_laugh0 = '<say-as interpret-as="interjection">Ha!</say-as>'
_laugh = '<say-as interpret-as="interjection">Ha ha!</say-as>'
_laugh2 = '<say-as interpret-as="interjection">Haha!</say-as>'
_laugh3 = '<say-as interpret-as="interjection">Hahaha!</say-as>'
_laugh4 = '<say-as interpret-as="interjection">Tee hee!</say-as>'
_bon_apetite = '<say-as interpret-as="interjection">bon appetit!</say-as>'
_duh = '<say-as interpret-as="interjection">duh.</say-as>'
_dum = ' <say-as interpret-as="interjection">Dum</say-as>,'

_spoiler_alert = '<say-as interpret-as="interjection">spoiler alert</say-as>'

_eureka = '<say-as interpret-as="interjection">eureka</say-as>'

#other languages - just for fun
_gesundheit = ' <say-as interpret-as="interjection">gesundheit!</say-as>,'


_gosh=' <say-as interpret-as="interjection">Gosh</say-as>'
_awful='<say-as interpret-as="interjection">awful!</say-as>'
_huh='<say-as interpret-as="interjection">huh?</say-as>'
_strange='<say-as interpret-as="interjection">strange</say-as>'

#car noises
_vroom=' <say-as interpret-as="interjection">vroom!</say-as>'

#animal noises/silly
_roar1 = '<say-as interpret-as="interjection">r!</say-as>'
_roar2 = '<say-as interpret-as="interjection">rr!</say-as>'

#messed up
_uh_oh = '<say-as interpret-as="interjection">uh oh</say-as>'
_oops = '<say-as interpret-as="interjection">oops!</say-as>'
_mybad='<say-as interpret-as="interjection">My bad</say-as>'

#sound effects

_kaching = '<say-as interpret-as="interjection">kaching!</say-as>'



#phrase
_phrase_really ='<prosody pitch="-20%" rate="80%">really</prosody>  <break time="50ms"/>'
_phrase_you='What do<prosody pitch="-20%" rate="70%">you</prosody>, want to talk about?'

#songs
# #<prosody pitch="-30%" rate="50%">Twinkle</prosody>
# <prosody pitch="+20%" rate="50%">Twinkle</prosody>
# <prosody pitch="+50%" rate="50%">Little</prosody>
# <prosody pitch="+35%" rate="50%">Staahr</prosody>,
# <prosody pitch="+10%" rate="70%">How</prosody>
# <prosody pitch="+20%" rate="70%">I</prosody>
# <prosody pitch="+5%" rate="70%">wahnnder</prosody>,
# <prosody pitch="+5%" rate="70%">what</prosody>
# <prosody pitch="+5%" rate="90%">you</prosody>
# <prosody pitch="+20%" rate="50%">aahr?</prosody>
_songTwinkle='<prosody pitch="-30%" rate="50%">Twinkle</prosody>' \
             ' <prosody pitch="+20%" rate="50%">Twinkle,</prosody>' \
             ' <prosody pitch="+50%" rate="50%">Little</prosody>' \
             ' <prosody pitch="+35%" rate="50%">Star</prosody>,' \
             ' <prosody pitch="+10%" rate="70%">How</prosody>' \
             '<prosody pitch="+20%" rate="70%">I</prosody>' \
             '<prosody pitch="+5%" rate="70%">wahnnder</prosody>,' \
             '<prosody pitch="+5%" rate="70%">what</prosody>' \
             '<prosody pitch="+5%" rate="90%">you</prosody>' \
             '<prosody pitch="+20%" rate="50%">are?</prosody>'

_songBeatBox1 = u'bm - ts bm bm'


#jokes
#animal
_jokeDyno='What do you <prosody pitch="+20%" rate="80%">call</prosody> it,' \
        ' when a <prosody pitch="+20%" rate="80%">dinosaur</prosody> ' \
        ' gets in a car accident? <break time="250ms"/> ' \
        ' Tyrannasaurus, <prosody pitch="+30%" rate="80%">wreck!</prosody> ' \
        ' <say-as interpret-as="interjection">Dum Dum!</say-as>. ' \
        ' <say-as interpret-as="interjection">He he!</say-as>. '

_jokeMovie='Why couldn\'t the kid see the <prosody pitch="+30%" rate="80%">pirate</prosody> movie? ' \
            ' <break time="250ms"/> Because it was <prosody pitch="+10%" rate="80%">rated</prosody>, ' \
            ' <say-as interpret-as="interjection">argh</say-as>. <say-as interpret-as="interjection">He he</say-as>. '


_jokeSports='Why was Cinderella <prosody pitch="+30%" rate="80%">banned</prosody>  from playing sports? ' \
            ' <break time="250ms"/> Because she always ran away from <prosody pitch="+10%" rate="80%">the ball.</prosody>, ' \
            ' <say-as interpret-as="interjection">ha ha!</say-as>. '

#


_positive_exclamation = [_awesome, _cool, _great, _super]  # _no_way, _super, _great]
_surprise = [_wow, _oh_my, _jeepers, _wowza, _wowzer]
_celebration = [_hurray, _hurrah]
_correct = [_bingo, _bravo, _way_to_go, _well_done]
_request = [_all_righty, _as_you_wish]
_sad = [_aw_man, _oh_boy, _aw]  # , _darn]
_acknowledge = [_gotcha, _you_bet]
_insulted = [_ouch, _ow, _ahem]
_songs = [_songTwinkle]
_accomplishment = [ _whew, _phew]





class Sound(object):
    def __init__(self, val):
        self.value = val

    def __get__(self, instance, owner):
        return "" + self.value + ","


class RandomSound(object):
    def __init__(self, val):
        self.value = val

    def __get__(self, instance, owner):
        return "" + random.choice(self.value) + ","


class Sounds(object):
    awesome = Sound(_awesome)
    # great = Sound(_great)
    cool = Sound(_cool)
    # no_way = Sound(_no_way)
    super_ = Sound(_super)

    wow = Sound(_wow)
    oh_my = Sound(_oh_my)
    jeepers = Sound(_jeepers)
    wowza = Sound(_wowza)
    wowzer = Sound(_wowzer)

    hurray = Sound(_hurray)
    hurrah = Sound(_hurrah)

    roar1=Sound(_roar1)
    roar2=Sound(_roar2)
    oops=Sound(_oops)

    vroom=Sound(_vroom)


    oohlala = Sound(_oohlala)

    voila = Sound(_voila)

    # movies
    spoiler_alert = Sound(_spoiler_alert)

    kaching=Sound(_kaching)
    eureka=Sound(_eureka)

    bingo = Sound(_bingo)
    bravo = Sound(_bravo)
    way_to_go = Sound(_way_to_go)
    well_done = Sound(_well_done)

    all_righty = Sound(_all_righty)
    as_you_wish = Sound(_as_you_wish)

    aw_man = Sound(_aw_man)
    # darn = Sound(_darn)
    oh_boy = Sound(_oh_boy)
    aw = Sound(_aw)


    whew = Sound(_whew)




    dum = Sound (_dum)

    gotcha = Sound(_gotcha)
    you_bet = Sound(_you_bet)

    ouch = Sound(_ouch)
    oy = Sound(_oy)
    ow = Sound(_ow)
    uh_oh =Sound(_uh_oh)
    uh_huh = Sound(_uh_huh)

    phrase_really = Sound(_phrase_really)
    phrase_whatdoyouwant = Sound(_phrase_you)
    laugh0 = Sound(_laugh0)
    laugh = Sound(_laugh)
    laugh2 = Sound(_laugh2)
    laugh3 = Sound(_laugh3)
    laugh4 = Sound(_laugh4)

    bon_apetite = Sound(_bon_apetite)
    ahem =  Sound(_ahem)
    mybad = Sound(_mybad)
    gosh=Sound(_gosh)
    awful = Sound(_awful)
    gosh=Sound(_gosh)
    huh=Sound(_huh)
    strange=Sound(_strange)
    well_well=Sound(_well_well)

    gesundheit=Sound(_gesundheit)

    sing_twinkle=Sound(_songTwinkle)

    joke_dyno = Sound( _jokeDyno )
    joke_movie= Sound( _jokeMovie)

    positive_exclamation = RandomSound(_positive_exclamation)
    surprise = RandomSound(_surprise)
    celebration = RandomSound(_celebration)
    correct = RandomSound(_correct)
    request = RandomSound(_request)
    sad = RandomSound(_sad)
    acknowledge = RandomSound(_acknowledge)
    insulted = RandomSound(_insulted)
    sing_song=RandomSound(_songs)
    accomplishment = RandomSound (_accomplishment)


    def acronym(self, value):
        return '<say-as interpret-as="spell-out">' + value + '</say-as>'

    # pause in milliseconds
    def pause(self, time=1000):
        interval = str(time)+"ms"
        return '<break time="{}"/>'.format(interval)

    def whisper(self, value):
        return '<amazon:effect name="whispered">{}</amazon:effect>'.format(value)

    def rate(self, string, _rate=1.0):
        _rate = rate_value(_rate)
        return '<prosody rate="{}">{}</prosody>'.format(_rate, string)

    def pitch(self, string, _pitch=1.0):
        _pitch = pitch_value(_pitch)
        return '<prosody pitch="{}">{}</prosody>'.format(_pitch, string)

    def excited(self, string, pitch=1.1, rate=1.1):
        pitch = pitch_value(pitch)
        rate = rate_value(rate)
        return '<prosody pitch="{}" rate="{}">{}</prosody>'.format(pitch, rate, string)

    def hesitant(self, string, rate=0.7):
        rate = rate_value(rate)
        return '<prosody rate="{}">{}</prosody>'.format(rate, string)

    def emphasis(self, string, pitch=0.9, rate=0.9):
        pitch = pitch_value(pitch)
        rate = rate_value(rate)
        return '<prosody pitch="{}" rate="{}">{}</prosody>'.format(pitch, rate, string)


def rate_value(x):
        # 100 = normal
        try:
            x = 100 * x
            x = str(x) + "%"
        except:
            x = "100%"

        return x


def pitch_value(x):
        # + -
        try:
            x = x * 100
            x = x - 100
            if x > 0:
                x = "+" + str(x) + "%"
            else:
                x = str(x) + "%"
        except:
            x = "+1%"

        return x

```

**Usage:**

```python
from Sounds import Sounds

ssml = Sounds()

# string for awesome interjection
ssml.awesome

# returns string for a random positive exclamation
ssml.positive_exclamation

# returns a stronger you, for example: what do YOU think?
ssml.emphasis("you")

# returns a whispered string
ssml.whisper("silent")

# returns a string at 1.5* normal speed
ssml.rate("fast", 1.5)

# returns a pause of 1500 ms
ssml.pause(1500)

```

***

**Speech modifiers currently supported:**
* acronym("FBI")
* pause(1000)
* whisper("hello")
* excited("hello")
* emphasis("you")
* hesitant("hello")
* rate("hello", rate=1.5)
* pitch("hello", pitch=1.5)


***

**Categories of SSML interjections currently supported:**
* positive_exclamation
* surprise
* celebration
* correct
* request
* sad
* acknowledge
* insulted

Contents of these categories can be looked at inside Sounds.py
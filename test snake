import pyglet
from random import randrange
import random
SIRKA = 1200
VYSKA = 600

VELIKOST_POLICKO = 20

window =pyglet.window.Window(width = SIRKA, height = VYSKA)

smer_x = VELIKOST_POLICKO
smer_y = 0

sirka = SIRKA // 2
vyska = VYSKA // 2
x = SIRKA // 2
y = VYSKA // 2
had = [
    (SIRKA // 2, VYSKA // 2),
    (SIRKA // 2 - VELIKOST_POLICKO, VYSKA // 2),
    (SIRKA // 2 - 2 * VELIKOST_POLICKO, VYSKA // 2),
]

jidlo = (100, 100)
obrazek_1 = pyglet.image.load('apple.png')
jidlo_sprite = pyglet.sprite.Sprite(obrazek_1)
obrazek_hlava = pyglet.image.load('head.png')

obrazek_hlava.anchor_x = obrazek_hlava.width // 2
obrazek_hlava.anchor_y = obrazek_hlava.height // 2

hlava_sprite = pyglet.sprite.Sprite(obrazek_hlava)
uhel_hlavy = 0

jidlo_sprite.scale_x = VELIKOST_POLICKO / obrazek_1.width
jidlo_sprite.scale_y = VELIKOST_POLICKO / obrazek_1.height
jidlo_sprite.x, jidlo_sprite.y = jidlo

# obrazek_hlava.anchor_x = obrazek_hlava.width // 2
# obrazek_hlava.anchor_y = obrazek_hlava.height // 2

hlava_sprite.scale_x = VELIKOST_POLICKO / obrazek_hlava.width
hlava_sprite.scale_y = VELIKOST_POLICKO / obrazek_hlava.height



game_over = False

def vykresli():
    window.clear()
    for clanek_x, clanek_y in had:
        # if (clanek_x, clanek_y) == had[0]:
        #     hlava_sprite.x = clanek_x
        #     hlava_sprite.y = clanek_y
        #     hlava_sprite.draw()
        # else:
            pyglet.shapes.Rectangle(clanek_x, clanek_y, VELIKOST_POLICKO, VELIKOST_POLICKO, color=(0, 255, 0)).draw()
    jidlo_sprite.draw()
    if game_over == True:
        finito()


def tik(dt):
    global game_over
    global jidlo
    if game_over:       
        return
    hlava_x, hlava_y = had[0]
    nova_hlava = (hlava_x + smer_x, hlava_y + smer_y)
    had.insert(0, nova_hlava)
    if nova_hlava[0] < 0 or nova_hlava[0] > SIRKA:
        game_over = True
    if nova_hlava[1] < 0 or nova_hlava[1] > VYSKA:
        game_over = True
    if nova_hlava in had[1:]:
        game_over = True
    if nova_hlava == jidlo: 
        jidlo = (random.randrange(0, SIRKA, VELIKOST_POLICKO), random.randrange(0, VYSKA, VELIKOST_POLICKO))
        jidlo_sprite.x, jidlo_sprite.y = jidlo
    else:
        had.pop()
    
pyglet.clock.schedule_interval(tik, 1/5)


def finito():
       pyglet.text.Label("Game Over",
                      font_size=48,
                      x= SIRKA // 2, y= VYSKA // 2,
                      anchor_x="center", anchor_y="center",
                      color=(255, 165, 0)).draw()

def key_pressed(symbol, modifiers):
    global smer_x, smer_y
    global hlava_sprite
    global uhel_hlavy
    if symbol == pyglet.window.key.UP and smer_y == 0:
        smer_x, smer_y = 0, VELIKOST_POLICKO
        # hlava_sprite.rotation = 270
    elif symbol == pyglet.window.key.DOWN and smer_y == 0:
        smer_x, smer_y = 0, -VELIKOST_POLICKO
        # hlava_sprite.rotation = 90

    elif symbol == pyglet.window.key.LEFT and smer_x == 0:
        smer_x, smer_y = -VELIKOST_POLICKO, 0
        # hlava_sprite.rotation = 180
    elif symbol == pyglet.window.key.RIGHT and smer_x == 0:
        smer_x, smer_y = VELIKOST_POLICKO, 0
        # hlava_sprite.rotation = 0


window.push_handlers(on_draw=vykresli,
                    on_key_press=key_pressed)
pyglet.app.run()



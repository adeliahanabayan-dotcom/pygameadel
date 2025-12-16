# pygameadel
import pygame
import time
import random

pygame.init()

# Warna
putih = (255, 255, 255)
hitam = (0, 0, 0)
merah = (213, 50, 80)
hijau = (0, 255, 0)

# Ukuran layar
lebar = 600
tinggi = 400

layar = pygame.display.set_mode((lebar, tinggi))
pygame.display.set_caption("Game Ular - Snake Game")

clock = pygame.time.Clock()

ukuran_ulart = 10
kecepatan_ulart = 15

font_style = pygame.font.SysFont("bahnschrift", 25)
score_font = pygame.font.SysFont("comicsansms", 25)

def skor(score):
    value = score_font.render("Skor: " + str(score), True, putih)
    layar.blit(value, [0, 0])

def ular(ukuran_ulart, list_ular):
    for x in list_ular:
        pygame.draw.rect(layar, hijau, [x[0], x[1], ukuran_ulart, ukuran_ulart])

def pesan(msg, color):
    mesg = font_style.render(msg, True, color)
    layar.blit(mesg, [lebar / 6, tinggi / 3])

def game_loop():
    game_over = False
    game_close = False

    x1 = lebar / 2
    y1 = tinggi / 2

    x1_change = 0
    y1_change = 0

    list_ular = []
    panjang_ular = 1

    makanan_x = round(random.randrange(0, lebar - ukuran_ulart) / 10.0) * 10.0
    makanan_y = round(random.randrange(0, tinggi - ukuran_ulart) / 10.0) * 10.0

    while not game_over:

        while game_close:
            layar.fill(hitam)
            pesan("Kalah! Tekan C untuk main lagi atau Q untuk keluar", merah)
            skor(panjang_ular - 1)
            pygame.display.update()

            for event in pygame.event.get():
                if event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_q:
                        game_over = True
                        game_close = False
                    if event.key == pygame.K_c:
                        game_loop()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                game_over = True
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_LEFT:
                    x1_change = -ukuran_ulart
                    y1_change = 0
                elif event.key == pygame.K_RIGHT:
                    x1_change = ukuran_ulart
                    y1_change = 0
                elif event.key == pygame.K_UP:
                    y1_change = -ukuran_ulart
                    x1_change = 0
                elif event.key == pygame.K_DOWN:
                    y1_change = ukuran_ulart
                    x1_change = 0

        # Batas layar → kalah
        if x1 >= lebar or x1 < 0 or y1 >= tinggi or y1 < 0:
            game_close = True

        x1 += x1_change
        y1 += y1_change
        layar.fill(hitam)

        pygame.draw.rect(layar, merah, [makanan_x, makanan_y, ukuran_ulart, ukuran_ulart])

        kepala_ular = []
        kepala_ular.append(x1)
        kepala_ular.append(y1)
        list_ular.append(kepala_ular)

        if len(list_ular) > panjang_ular:
            del list_ular[0]

        # Jika kepala menyentuh badan → kalah
        for x in list_ular[:-1]:
            if x == kepala_ular:
                game_close = True

        ular(ukuran_ulart, list_ular)
        skor(panjang_ular - 1)

        pygame.display.update()

        # Ular makan makanan
        if x1 == makanan_x and y1 == makanan_y:
            makanan_x = round(random.randrange(0, lebar - ukuran_ulart) / 10.0) * 10.0
            makanan_y = round(random.randrange(0, tinggi - ukuran_ulart) / 10.0) * 10.0
            panjang_ular += 1

        clock.tick(kecepatan_ulart)

    pygame.quit()
    quit()

game_loop()

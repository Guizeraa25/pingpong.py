# pingpong.py
Jogo de pingpong multiplayer

import pygame
import sys
import random

pygame.init()

# =========================
# CONFIGURAÇÕES
# =========================
WIDTH = 900
HEIGHT = 500
FPS = 60

WHITE = (255, 255, 255)
BLACK = (0, 0, 0)

screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Ping Pong Retro")

clock = pygame.time.Clock()

font_big = pygame.font.SysFont("arial", 60)
font_small = pygame.font.SysFont("arial", 30)

# =========================
# OBJETOS
# =========================
paddle_width = 15
paddle_height = 100
ball_size = 15

player1 = pygame.Rect(30, HEIGHT//2 - paddle_height//2, paddle_width, paddle_height)
player2 = pygame.Rect(WIDTH - 45, HEIGHT//2 - paddle_height//2, paddle_width, paddle_height)
ball = pygame.Rect(WIDTH//2, HEIGHT//2, ball_size, ball_size)

ball_speed_x = 5 * random.choice((1, -1))
ball_speed_y = 5 * random.choice((1, -1))

p1_score = 0
p2_score = 0

game_state = "menu"  # menu, playing, game_over
winner = ""

# =========================
# FUNÇÕES
# =========================
def reset_ball():
    global ball_speed_x, ball_speed_y
    ball.center = (WIDTH//2, HEIGHT//2)
    ball_speed_x = 5 * random.choice((1, -1))
    ball_speed_y = 5 * random.choice((1, -1))


def draw_text(text, font, color, x, y):
    render = font.render(text, True, color)
    screen.blit(render, (x, y))


# =========================
# LOOP PRINCIPAL
# =========================
while True:
    clock.tick(FPS)
    screen.fill(BLACK)

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()

        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_SPACE:
                if game_state == "menu":
                    p1_score = 0
                    p2_score = 0
                    reset_ball()
                    game_state = "playing"
                elif game_state == "game_over":
                    game_state = "menu"

    keys = pygame.key.get_pressed()

    # =========================
    # MENU
    # =========================
    if game_state == "menu":
        draw_text("PING PONG RETRO", font_big, WHITE, WIDTH//2 - 250, HEIGHT//2 - 80)
        draw_text("PLAY GAME - Press SPACE", font_small, WHITE, WIDTH//2 - 170, HEIGHT//2)

    # =========================
    # JOGANDO
    # =========================
    elif game_state == "playing":

        # Player 1 (E sobe, D desce)
        if keys[pygame.K_e] and player1.top > 0:
            player1.y -= 6
        if keys[pygame.K_d] and player1.bottom < HEIGHT:
            player1.y += 6

        # Player 2 (Setas)
        if keys[pygame.K_UP] and player2.top > 0:
            player2.y -= 6
        if keys[pygame.K_DOWN] and player2.bottom < HEIGHT:
            player2.y += 6

        # Movimento da bola
        ball.x += ball_speed_x
        ball.y += ball_speed_y

        # Colisão topo/baixo
        if ball.top <= 0 or ball.bottom >= HEIGHT:
            ball_speed_y *= -1

        # Colisão com jogadores
        if ball.colliderect(player1) or ball.colliderect(player2):
            ball_speed_x *= -1

        # Pontuação
        if ball.left <= 0:
            p2_score += 1
            reset_ball()

        if ball.right >= WIDTH:
            p1_score += 1
            reset_ball()

        # Verifica vitória
        if p1_score == 5:
            winner = "PLAYER 1 VENCEU!"
            game_state = "game_over"

        if p2_score == 5:
            winner = "PLAYER 2 VENCEU!"
            game_state = "game_over"

        # Desenhos
        pygame.draw.rect(screen, WHITE, player1)
        pygame.draw.rect(screen, WHITE, player2)
        pygame.draw.ellipse(screen, WHITE, ball)
        pygame.draw.aaline(screen, WHITE, (WIDTH//2, 0), (WIDTH//2, HEIGHT))

        # Placar (canto superior direito)
        score_text = f"{p1_score}  x  {p2_score}"
        draw_text(score_text, font_small, WHITE, WIDTH - 120, 20)

    # =========================
    # GAME OVER
    # =========================
    elif game_state == "game_over":
        draw_text(winner, font_big, WHITE, WIDTH//2 - 250, HEIGHT//2 - 50)
        draw_text("Press SPACE para voltar", font_small, WHITE, WIDTH//2 - 160, HEIGHT//2 + 20)

    pygame.display.flip()

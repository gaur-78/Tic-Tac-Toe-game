# Tic-Tac-Toe-game
It is basically a game which is known as Tic Tac Toe and is played with  your device etc Laptop, Mobile.
!pip3 install pygame numpy
import sys
import pygame
import numpy as np 
pygame.init()
WHITE = (255, 255, 255)
GRAY = (180, 180, 180)
RED = (255, 0, 0)
GREEN = (0, 255, 0)
BLACK = (0, 0, 0)
WIDTH = 300 
HEIGHT = 300
LINE_WIDTH = 5
BOARD_ROWS = 3
BOARD_COLS = 3
SQAURE_SIZE = WIDTH // BOARD_COLS
CIRCLE_RADIUS = SQAURE_SIZE // 3
CIRCLE_WIDTH = 15
CORSS_WIDTH = 25

screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption('Tic Tac Toe AI')
screen.fill(BLACK)

board = np.zeros((BOARD_ROWS, BOARD_COLS))

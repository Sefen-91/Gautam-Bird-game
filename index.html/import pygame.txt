import pygame
import random
import sys
import math

# Initialize pygame
pygame.init()
pygame.mixer.init()

# Screen dimensions - Get the display info for dynamic sizing
display_info = pygame.display.Info()
MAX_WIDTH = display_info.current_w
MAX_HEIGHT = display_info.current_h

# Default window size (can be resized)
WIDTH, HEIGHT = 800, 600
SCREEN = pygame.display.set_mode((WIDTH, HEIGHT), pygame.RESIZABLE)
pygame.display.set_caption("Flappy Bird - Press F11 for Fullscreen, F to toggle maximized")

# Colors
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
PIPE_COLOR = (34, 139, 34)
BIRD_COLOR = (255, 215, 0)
BACKGROUND = (135, 206, 235)  # Sky blue
GROUND_COLOR = (222, 184, 135)  # Tan
SHADOW_COLOR = (0, 100, 0)

# Game variables (these will scale with window size)
BASE_WIDTH = 600  # Original reference width
BASE_HEIGHT = 600  # Original reference height

def get_scaled_value(base_value, dimension='width'):
    """Scale values based on current window size"""
    if dimension == 'width':
        return int(base_value * WIDTH / BASE_WIDTH)
    else:
        return int(base_value * HEIGHT / BASE_HEIGHT)

def get_game_variables():
    """Get scaled game variables based on current window size"""
    return {
        'GRAVITY': 0.5 * HEIGHT / BASE_HEIGHT,
        'BIRD_JUMP': -8 * HEIGHT / BASE_HEIGHT,
        'PIPE_WIDTH': get_scaled_value(60),
        'PIPE_GAP': get_scaled_value(150, 'height'),
        'PIPE_SPEED': 3 * WIDTH / BASE_WIDTH,
        'FPS': 60,
        'GROUND_HEIGHT': get_scaled_value(50, 'height')
    }

class GameState:
    MENU = 0
    PLAYING = 1
    GAME_OVER = 2

class Bird:
    def __init__(self):
        self.reset_position()
        self.load_image()

    def reset_position(self):
        game_vars = get_game_variables()
        self.x = get_scaled_value(60)
        self.y = HEIGHT // 2
        self.vel = 0
        self.radius = get_scaled_value(25, 'height')
        self.angle = 0
        self.animation_frame = 0
        self.wing_animation = 0

    def load_image(self):
        try:
            self.original_image = pygame.image.load("Gautam(1).jpg")
            self.update_image_size()
            print("Friend's image loaded successfully!")
        except pygame.error as e:
            print(f"Could not load friend's image: {e}")
            print("Make sure you have a file named 'Gautam.jpg'")
            print("Falling back to default bird graphics...")
            self.image = None
            self.original_image = None

    def update_image_size(self):
        """Update image size when window is resized"""
        if self.original_image:
            image_size = (self.radius * 2, self.radius * 2)
            self.image = pygame.transform.scale(self.original_image, image_size)
            self.image = self.image.convert_alpha()

    def update(self):
        game_vars = get_game_variables()
        self.vel += game_vars['GRAVITY']
        self.y += self.vel
        
        # Update rotation based on velocity
        self.angle = max(-30, min(30, self.vel * 3))
        
        # Wing animation
        self.wing_animation += 0.3
        if self.wing_animation > 2 * math.pi:
            self.wing_animation = 0

    def jump(self):
        game_vars = get_game_variables()
        self.vel = game_vars['BIRD_JUMP']

    def draw(self):
        if self.image:
            # Draw friend's image with rotation
            rotated_image = pygame.transform.rotate(self.image, -self.angle)
            
            image_rect = rotated_image.get_rect()
            image_rect.center = (int(self.x), int(self.y))
            
            # Draw shadow first
            shadow_rect = image_rect.copy()
            shadow_offset = max(2, get_scaled_value(3, 'width'))
            shadow_rect.x += shadow_offset
            shadow_rect.y += shadow_offset
            
            shadow_surface = rotated_image.copy()
            shadow_surface.fill((0, 0, 0, 100), special_flags=pygame.BLEND_RGBA_MULT)
            SCREEN.blit(shadow_surface, shadow_rect)
            
            SCREEN.blit(rotated_image, image_rect)
            
        else:
            # Fallback to original bird graphics
            wing_offset = int(math.sin(self.wing_animation) * get_scaled_value(3, 'height'))
            
            # Shadow
            pygame.draw.circle(SCREEN, (200, 200, 200), 
                             (int(self.x + 2), int(self.y + 2)), self.radius)
            
            # Main body
            pygame.draw.circle(SCREEN, BIRD_COLOR, 
                             (int(self.x), int(self.y)), self.radius)
            
            # Wing
            wing_width = get_scaled_value(25)
            wing_height = get_scaled_value(15, 'height')
            pygame.draw.ellipse(SCREEN, (255, 165, 0), 
                              (self.x - wing_width//2, self.y - wing_height//2 + wing_offset, 
                               wing_width, wing_height))
            
            # Eye
            eye_radius = get_scaled_value(6, 'height')
            pupil_radius = get_scaled_value(3, 'height')
            pygame.draw.circle(SCREEN, WHITE, 
                             (int(self.x + eye_radius), int(self.y - eye_radius)), eye_radius)
            pygame.draw.circle(SCREEN, BLACK, 
                             (int(self.x + eye_radius + 2), int(self.y - eye_radius)), pupil_radius)
            
            # Beak
            beak_length = get_scaled_value(10)
            beak_height = get_scaled_value(6, 'height')
            beak_points = [(self.x + self.radius, self.y), 
                          (self.x + self.radius + beak_length, self.y - beak_height//2), 
                          (self.x + self.radius + beak_length, self.y + beak_height//2)]
            pygame.draw.polygon(SCREEN, (255, 140, 0), beak_points)

    def get_rect(self):
        return pygame.Rect(self.x - self.radius, self.y - self.radius, 
                          self.radius * 2, self.radius * 2)

    def resize_update(self):
        """Update bird properties when window is resized"""
        self.radius = get_scaled_value(25, 'height')
        if self.original_image:
            self.update_image_size()

class Pipe:
    def __init__(self):
        game_vars = get_game_variables()
        self.x = WIDTH
        self.height = random.randint(get_scaled_value(100, 'height'), 
                                   HEIGHT - game_vars['PIPE_GAP'] - game_vars['GROUND_HEIGHT'] - get_scaled_value(100, 'height'))
        self.passed = False
        self.load_images()

    def load_images(self):
        # List of possible bottle image files - add as many as you want!
        self.bottle_files = [
            # First pair of bottles
            ("jack da.jpg", "jag.jpg"),
            # Add more bottle pairs here - just add the filenames of your bottle images
            ("oak.png", "bombay.png"),
            ("chivas.png", "monkey.png"),
            ("dog.png", "baileys.png"),
            ("black.png", "old.png"),
            ("magic.png", "smirnoff.png"),
        ]
        
        # Randomly select which bottle pair to use for this pipe
        selected_pair = random.choice(self.bottle_files)
        top_bottle_file = selected_pair[0]
        bottom_bottle_file = selected_pair[1]
        
        try:
            # Load the randomly selected bottle images
            self.original_top_image = pygame.image.load(top_bottle_file)
            print(f"Top bottle image loaded: {top_bottle_file}")
            
            self.original_bottom_image = pygame.image.load(bottom_bottle_file)
            print(f"Bottom bottle image loaded: {bottom_bottle_file}")
            
            # Store the filenames for reference
            self.top_bottle_name = top_bottle_file
            self.bottom_bottle_name = bottom_bottle_file
            
            self.update_image_sizes()
            self.use_images = True
            
        except pygame.error as e:
            print(f"Could not load bottle images: {e}")
            print(f"Tried to load: {top_bottle_file} and {bottom_bottle_file}")
            print("Make sure all your bottle image files are in the same folder as the game")
            print("Available bottle pairs in code:")
            for i, pair in enumerate(self.bottle_files, 1):
                print(f"  Pair {i}: {pair[0]} + {pair[1]}")
            print("Falling back to default bottle graphics...")
            self.use_images = False
            self.original_top_image = None
            self.original_bottom_image = None

    def update_image_sizes(self):
        """Update image sizes when window is resized"""
        if self.original_top_image and self.original_bottom_image:
            game_vars = get_game_variables()
            try:
                self.top_image = pygame.transform.scale(self.original_top_image, 
                                                      (game_vars['PIPE_WIDTH'], self.height))
                
                bottom_height = HEIGHT - self.height - game_vars['PIPE_GAP'] - game_vars['GROUND_HEIGHT']
                self.bottom_image = pygame.transform.scale(self.original_bottom_image, 
                                                         (game_vars['PIPE_WIDTH'], bottom_height))
                
                self.top_image = self.top_image.convert_alpha()
                self.bottom_image = self.bottom_image.convert_alpha()
            except:
                self.use_images = False

    def update(self):
        game_vars = get_game_variables()
        self.x -= game_vars['PIPE_SPEED']
        
        if self.use_images and self.original_top_image and self.original_bottom_image:
            self.update_image_sizes()

    def draw(self):
        game_vars = get_game_variables()
        
        if self.use_images and hasattr(self, 'top_image') and hasattr(self, 'bottom_image'):
            # Draw bottle images with shadows
            shadow_offset = max(2, get_scaled_value(3))
            
            # Create shadow surfaces for bottles
            top_shadow = self.top_image.copy()
            top_shadow.fill((0, 0, 0, 60), special_flags=pygame.BLEND_RGBA_MULT)
            
            bottom_shadow = self.bottom_image.copy()
            bottom_shadow.fill((0, 0, 0, 60), special_flags=pygame.BLEND_RGBA_MULT)
            
            # Draw shadows
            SCREEN.blit(top_shadow, (self.x + shadow_offset, shadow_offset))
            SCREEN.blit(bottom_shadow, (self.x + shadow_offset, self.height + game_vars['PIPE_GAP'] + shadow_offset))
            
            # Draw main bottle images
            SCREEN.blit(self.top_image, (self.x, 0))
            SCREEN.blit(self.bottom_image, (self.x, self.height + game_vars['PIPE_GAP']))
            
        else:
            # Fallback to bottle-shaped graphics instead of pipes
            shadow_offset = max(2, get_scaled_value(3))
            bottle_width = game_vars['PIPE_WIDTH']
            neck_width = bottle_width // 3
            neck_height = get_scaled_value(30, 'height')
            
            # Top bottle (upside down)
            # Shadow
            pygame.draw.rect(SCREEN, SHADOW_COLOR, 
                            (self.x + shadow_offset, shadow_offset, bottle_width, self.height - neck_height))
            pygame.draw.rect(SCREEN, SHADOW_COLOR, 
                            (self.x + bottle_width//2 - neck_width//2 + shadow_offset, 
                             self.height - neck_height + shadow_offset, neck_width, neck_height))
            
            # Main bottle body (top)
            pygame.draw.rect(SCREEN, (139, 69, 19),  # Brown bottle color
                            (self.x, 0, bottle_width, self.height - neck_height))
            # Bottle neck (top)
            pygame.draw.rect(SCREEN, (160, 82, 45),  # Lighter brown for neck
                            (self.x + bottle_width//2 - neck_width//2, self.height - neck_height, 
                             neck_width, neck_height))
            
            # Add bottle cap/cork (top)
            cap_height = get_scaled_value(8, 'height')
            pygame.draw.rect(SCREEN, (101, 67, 33),  # Dark brown cap
                            (self.x + bottle_width//2 - neck_width//2 - 2, self.height - neck_height, 
                             neck_width + 4, cap_height))
            
            # Bottom bottle
            bottom_y = self.height + game_vars['PIPE_GAP']
            bottom_height = HEIGHT - self.height - game_vars['PIPE_GAP'] - game_vars['GROUND_HEIGHT']
            
            # Shadow
            pygame.draw.rect(SCREEN, SHADOW_COLOR, 
                            (self.x + shadow_offset, bottom_y + neck_height + shadow_offset, 
                             bottle_width, bottom_height - neck_height))
            pygame.draw.rect(SCREEN, SHADOW_COLOR, 
                            (self.x + bottle_width//2 - neck_width//2 + shadow_offset, bottom_y + shadow_offset, 
                             neck_width, neck_height))
            
            # Bottle neck (bottom)
            pygame.draw.rect(SCREEN, (160, 82, 45),
                            (self.x + bottle_width//2 - neck_width//2, bottom_y, 
                             neck_width, neck_height))
            # Main bottle body (bottom)
            pygame.draw.rect(SCREEN, (139, 69, 19),
                            (self.x, bottom_y + neck_height, bottle_width, bottom_height - neck_height))
            
            # Add bottle cap/cork (bottom)
            pygame.draw.rect(SCREEN, (101, 67, 33),
                            (self.x + bottle_width//2 - neck_width//2 - 2, bottom_y + neck_height - cap_height, 
                             neck_width + 4, cap_height))
            
            # Add bottle labels for more realism
            label_height = get_scaled_value(20, 'height')
            label_color = (245, 245, 220)  # Beige label
            
            # Top bottle label
            if self.height > neck_height + label_height + 20:
                pygame.draw.rect(SCREEN, label_color,
                                (self.x + 5, self.height - neck_height - label_height - 10, 
                                 bottle_width - 10, label_height))
                pygame.draw.rect(SCREEN, (139, 69, 19),
                                (self.x + 5, self.height - neck_height - label_height - 10, 
                                 bottle_width - 10, label_height), 2)
            
            # Bottom bottle label
            if bottom_height > neck_height + label_height + 20:
                pygame.draw.rect(SCREEN, label_color,
                                (self.x + 5, bottom_y + neck_height + 10, 
                                 bottle_width - 10, label_height))
                pygame.draw.rect(SCREEN, (139, 69, 19),
                                (self.x + 5, bottom_y + neck_height + 10, 
                                 bottle_width - 10, label_height), 2)

    def collide(self, bird_rect):
        game_vars = get_game_variables()
        
        if self.use_images and hasattr(self, 'top_image') and hasattr(self, 'bottom_image'):
            # Ultra-precise collision for bottle images based on your actual bottle shapes
            
            bottle_width = game_vars['PIPE_WIDTH']
            # Make neck even narrower to match your bottle images better
            neck_width = bottle_width // 4  # Even narrower neck for more accurate collision
            
            # Top bottle collision (upside down Jack Daniels)
            # The neck area should be very narrow, matching the actual bottle neck
            neck_height = get_scaled_value(35, 'height')  # Adjust based on your bottle proportions
            
            # Top bottle body (main wide part)
            top_body_height = max(0, self.height - neck_height)
            if top_body_height > 10:  # Only create body collision if there's enough space
                top_body_rect = pygame.Rect(self.x, 0, bottle_width, top_body_height)
                if bird_rect.colliderect(top_body_rect):
                    return True
            
            # Top bottle neck (very narrow part near the gap)
            if self.height > neck_height:  # Only create neck collision if bottle is tall enough
                top_neck_rect = pygame.Rect(
                    self.x + bottle_width//2 - neck_width//2, 
                    self.height - neck_height, 
                    neck_width, 
                    neck_height
                )
                if bird_rect.colliderect(top_neck_rect):
                    return True
            
            # Bottom bottle collision (right-side up Jägermeister)
            bottom_start_y = self.height + game_vars['PIPE_GAP']
            bottom_total_height = HEIGHT - self.height - game_vars['PIPE_GAP'] - game_vars['GROUND_HEIGHT']
            
            # Bottom bottle neck (narrow part at top of bottom bottle)
            if bottom_total_height > neck_height:  # Only create neck collision if bottle is tall enough
                bottom_neck_rect = pygame.Rect(
                    self.x + bottle_width//2 - neck_width//2,
                    bottom_start_y,
                    neck_width,
                    neck_height
                )
                if bird_rect.colliderect(bottom_neck_rect):
                    return True
            
            # Bottom bottle body (main wide part)
            bottom_body_height = max(0, bottom_total_height - neck_height)
            if bottom_body_height > 10:  # Only create body collision if there's enough space
                bottom_body_rect = pygame.Rect(
                    self.x,
                    bottom_start_y + neck_height,
                    bottle_width,
                    bottom_body_height
                )
                if bird_rect.colliderect(bottom_body_rect):
                    return True
            
            return False
            
        else:
            # Bottle-shaped collision for fallback graphics
            bottle_width = game_vars['PIPE_WIDTH']
            neck_width = bottle_width // 4
            neck_height = get_scaled_value(30, 'height')
            
            # Top bottle collision
            top_body_rect = pygame.Rect(self.x, 0, bottle_width, max(0, self.height - neck_height))
            top_neck_rect = pygame.Rect(
                self.x + bottle_width//2 - neck_width//2, 
                max(0, self.height - neck_height), 
                neck_width, 
                min(neck_height, self.height)
            )
            
            # Bottom bottle collision
            bottom_start_y = self.height + game_vars['PIPE_GAP']
            bottom_total_height = HEIGHT - self.height - game_vars['PIPE_GAP'] - game_vars['GROUND_HEIGHT']
            
            bottom_neck_rect = pygame.Rect(
                self.x + bottle_width//2 - neck_width//2,
                bottom_start_y,
                neck_width,
                min(neck_height, bottom_total_height)
            )
            bottom_body_rect = pygame.Rect(
                self.x,
                bottom_start_y + min(neck_height, bottom_total_height),
                bottle_width,
                max(0, bottom_total_height - neck_height)
            )
            
            return (bird_rect.colliderect(top_body_rect) or 
                    bird_rect.colliderect(top_neck_rect) or 
                    bird_rect.colliderect(bottom_neck_rect) or 
                    bird_rect.colliderect(bottom_body_rect))

class Cloud:
    def __init__(self, x, y, layer=0):
        self.x = x
        self.y = y
        self.layer = layer
        
        # Layer properties
        if layer == 0:  # Background
            self.speed = 0.3
            self.alpha = 120
            self.size_mult = 1.2
        elif layer == 1:  # Middle
            self.speed = 0.6
            self.alpha = 160
            self.size_mult = 1.0
        else:  # Foreground
            self.speed = 1.0
            self.alpha = 200
            self.size_mult = 0.8
        
        # Random cloud properties
        base_width = random.randint(60, 100)
        base_height = random.randint(30, 50)
        
        self.width = get_scaled_value(base_width) * self.size_mult
        self.height = get_scaled_value(base_height, 'height') * self.size_mult
        
        # Create cloud bubbles
        self.bubbles = []
        num_bubbles = random.randint(3, 6)
        for i in range(num_bubbles):
            bubble = {
                'x_offset': random.randint(-int(self.width//3), int(self.width//3)),
                'y_offset': random.randint(-int(self.height//3), int(self.height//3)),
                'radius': random.randint(int(self.width//6), int(self.width//3))
            }
            self.bubbles.append(bubble)

    def update(self, base_speed):
        self.x -= base_speed * self.speed
        
        # Wrap around
        if self.x + self.width < -100:
            self.x = WIDTH + random.randint(100, 300)
            # Sometimes change y position
            if random.random() < 0.3:
                self.y = random.randint(get_scaled_value(30, 'height'), 
                                      get_scaled_value(150, 'height'))

    def draw(self):
        if self.x + self.width < -50 or self.x > WIDTH + 50:
            return
        
        # Create a temporary surface for the cloud
        cloud_surface = pygame.Surface((int(self.width + 60), int(self.height + 40)), pygame.SRCALPHA)
        
        # Draw bubbles
        for bubble in self.bubbles:
            bubble_x = int(self.width // 2 + bubble['x_offset'] + 30)
            bubble_y = int(self.height // 2 + bubble['y_offset'] + 20)
            radius = max(5, int(bubble['radius']))
            
            # Clamp to surface bounds
            bubble_x = max(radius, min(cloud_surface.get_width() - radius, bubble_x))
            bubble_y = max(radius, min(cloud_surface.get_height() - radius, bubble_y))
            
            pygame.draw.circle(cloud_surface, WHITE, (bubble_x, bubble_y), radius)
        
        # Apply alpha and blit to screen
        cloud_surface.set_alpha(self.alpha)
        SCREEN.blit(cloud_surface, (int(self.x - 30), int(self.y - 20)))

class Game:
    def __init__(self):
        self.clock = pygame.time.Clock()
        self.bird = Bird()
        self.pipes = []
        self.score = 0
        self.high_score = self.load_high_score()
        self.state = GameState.MENU
        self.pipe_timer = 0
        self.is_fullscreen = False
        self.is_maximized = False
        
        # Initialize cloud system
        self.clouds = []
        self.init_clouds()
        
        # Create scalable fonts
        self.update_fonts()

    def init_clouds(self):
        """Initialize clouds across all layers"""
        self.clouds = []
        
        # Create clouds for each layer
        for layer in range(3):
            if layer == 0:
                num_clouds = max(6, WIDTH // 150)
            elif layer == 1:
                num_clouds = max(4, WIDTH // 200)
            else:
                num_clouds = max(3, WIDTH // 250)
            
            for i in range(num_clouds):
                x = (i * (WIDTH // max(1, num_clouds))) + random.randint(-50, 50)
                y = random.randint(get_scaled_value(30, 'height'), 
                                 get_scaled_value(150, 'height'))
                cloud = Cloud(x, y, layer)
                self.clouds.append(cloud)

    def update_fonts(self):
        """Update font sizes based on current window size"""
        large_size = get_scaled_value(72, 'height')
        medium_size = get_scaled_value(48, 'height')
        small_size = get_scaled_value(36, 'height')
        
        self.font_large = pygame.font.Font(None, max(20, large_size))
        self.font_medium = pygame.font.Font(None, max(16, medium_size))
        self.font_small = pygame.font.Font(None, max(12, small_size))

    def load_high_score(self):
        try:
            with open("high_score.txt", "r") as f:
                return int(f.read())
        except:
            return 0

    def save_high_score(self):
        if self.score > self.high_score:
            self.high_score = self.score
            try:
                with open("high_score.txt", "w") as f:
                    f.write(str(self.high_score))
            except:
                pass

    def reset_game(self):
        self.bird = Bird()
        self.pipes = []
        self.score = 0
        self.pipe_timer = 0

    def toggle_fullscreen(self):
        """Toggle fullscreen mode"""
        global SCREEN, WIDTH, HEIGHT
        
        if self.is_fullscreen:
            # Exit fullscreen
            WIDTH, HEIGHT = 800, 600
            SCREEN = pygame.display.set_mode((WIDTH, HEIGHT), pygame.RESIZABLE)
            self.is_fullscreen = False
        else:
            # Enter fullscreen
            WIDTH, HEIGHT = MAX_WIDTH, MAX_HEIGHT
            SCREEN = pygame.display.set_mode((WIDTH, HEIGHT), pygame.FULLSCREEN)
            self.is_fullscreen = True
        
        self.update_fonts()
        self.bird.resize_update()
        self.init_clouds()

    def toggle_maximized(self):
        """Toggle maximized window (only works in windowed mode)"""
        global SCREEN, WIDTH, HEIGHT
        
        if not self.is_fullscreen:
            if self.is_maximized:
                # Restore to normal size
                WIDTH, HEIGHT = 800, 600
                SCREEN = pygame.display.set_mode((WIDTH, HEIGHT), pygame.RESIZABLE)
                self.is_maximized = False
            else:
                # Maximize window
                WIDTH, HEIGHT = MAX_WIDTH - 100, MAX_HEIGHT - 100
                SCREEN = pygame.display.set_mode((WIDTH, HEIGHT), pygame.RESIZABLE)
                self.is_maximized = True
            
            self.update_fonts()
            self.bird.resize_update()
            self.init_clouds()

    def handle_resize(self, new_size):
        """Handle window resize event"""
        global WIDTH, HEIGHT, SCREEN
        WIDTH, HEIGHT = new_size
        SCREEN = pygame.display.set_mode((WIDTH, HEIGHT), pygame.RESIZABLE)
        
        self.update_fonts()
        self.bird.resize_update()
        self.init_clouds()

    def handle_events(self):
        global WIDTH, HEIGHT
        
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                return False
            
            if event.type == pygame.VIDEORESIZE and not self.is_fullscreen:
                self.handle_resize((event.w, event.h))
            
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_F11:
                    self.toggle_fullscreen()
                
                elif event.key == pygame.K_f and not self.is_fullscreen:
                    self.toggle_maximized()
                
                elif event.key == pygame.K_SPACE:
                    if self.state == GameState.MENU:
                        self.state = GameState.PLAYING
                        self.reset_game()
                    elif self.state == GameState.PLAYING:
                        self.bird.jump()
                    elif self.state == GameState.GAME_OVER:
                        self.state = GameState.MENU
                
                elif event.key == pygame.K_ESCAPE:
                    if self.is_fullscreen:
                        self.toggle_fullscreen()
                    else:
                        return False
            
            if event.type == pygame.MOUSEBUTTONDOWN:
                if self.state == GameState.MENU:
                    self.state = GameState.PLAYING
                    self.reset_game()
                elif self.state == GameState.PLAYING:
                    self.bird.jump()
                elif self.state == GameState.GAME_OVER:
                    self.state = GameState.MENU
        
        return True

    def update_game(self):
        if self.state != GameState.PLAYING:
            return

        game_vars = get_game_variables()
        self.bird.update()
        
        # Check ground/ceiling collision
        if (self.bird.y > HEIGHT - game_vars['GROUND_HEIGHT'] - self.bird.radius or 
            self.bird.y < self.bird.radius):
            self.state = GameState.GAME_OVER
            self.save_high_score()
            return

        # Pipe generation
        self.pipe_timer += 1
        pipe_spawn_rate = max(60, int(90 * BASE_WIDTH / WIDTH))
        if self.pipe_timer > pipe_spawn_rate:
            self.pipes.append(Pipe())
            self.pipe_timer = 0

        # Update pipes
        pipes_to_remove = []
        for pipe in self.pipes:
            pipe.update()
            
            # Check collision
            if pipe.collide(self.bird.get_rect()):
                self.state = GameState.GAME_OVER
                self.save_high_score()
                return
            
            # Score when passing pipe
            if not pipe.passed and pipe.x + game_vars['PIPE_WIDTH'] < self.bird.x:
                pipe.passed = True
                self.score += 1
            
            # Remove off-screen pipes
            if pipe.x + game_vars['PIPE_WIDTH'] < 0:
                pipes_to_remove.append(pipe)
        
        for pipe in pipes_to_remove:
            self.pipes.remove(pipe)

    def draw_background(self):
        game_vars = get_game_variables()
        
        # Sky gradient background
        SCREEN.fill(BACKGROUND)
        
        # Update and draw clouds
        base_speed = max(0.5, game_vars['PIPE_SPEED'] / 6)
        for cloud in self.clouds:
            cloud.update(base_speed)
            cloud.draw()
        
        # Ground
        pygame.draw.rect(SCREEN, GROUND_COLOR, 
                        (0, HEIGHT - game_vars['GROUND_HEIGHT'], WIDTH, game_vars['GROUND_HEIGHT']))
        
        # Ground pattern
        pattern_spacing = get_scaled_value(20)
        for x in range(0, WIDTH, pattern_spacing):
            pygame.draw.line(SCREEN, (200, 150, 100), 
                           (x, HEIGHT - game_vars['GROUND_HEIGHT']), 
                           (x, HEIGHT), max(1, get_scaled_value(2)))

    def draw_menu(self):
        # Title
        title_text = self.font_large.render("Gautam Bird", True, BLACK)
        title_rect = title_text.get_rect(center=(WIDTH//2, HEIGHT//2 - get_scaled_value(100, 'height')))
        SCREEN.blit(title_text, title_rect)
        
        # Instructions
        start_text = self.font_medium.render("Click to fly Gautam", True, BLACK)
        start_rect = start_text.get_rect(center=(WIDTH//2, HEIGHT//2))
        SCREEN.blit(start_text, start_rect)
        
        # High score
        high_score_text = self.font_small.render(f"High Score: {self.high_score}", True, BLACK)
        high_score_rect = high_score_text.get_rect(center=(WIDTH//2, HEIGHT//2 + get_scaled_value(50, 'height')))
        SCREEN.blit(high_score_text, high_score_rect)
        
        # Controls
        controls = [
            "F11: Fullscreen",
            "F: Maximize Window",
            "ESC: Quit"
        ]
        
        for i, control in enumerate(controls):
            control_text = self.font_small.render(control, True, BLACK)
            control_rect = control_text.get_rect(center=(WIDTH//2, HEIGHT - get_scaled_value(80, 'height') + i * get_scaled_value(25, 'height')))
            SCREEN.blit(control_text, control_rect)

    def draw_game_over(self):
        # Game Over text
        game_over_text = self.font_large.render("Nee Oombi", True, BLACK)
        game_over_rect = game_over_text.get_rect(center=(WIDTH//2, HEIGHT//2 - get_scaled_value(100, 'height')))
        SCREEN.blit(game_over_text, game_over_rect)
        
        # Final score
        score_text = self.font_medium.render(f"Score: {self.score}", True, BLACK)
        score_rect = score_text.get_rect(center=(WIDTH//2, HEIGHT//2 - get_scaled_value(50, 'height')))
        SCREEN.blit(score_text, score_rect)
        
        # High score
        if self.score >= self.high_score:
            new_high_text = self.font_small.render("New High Score!", True, (255, 0, 0))
            new_high_rect = new_high_text.get_rect(center=(WIDTH//2, HEIGHT//2 - get_scaled_value(10, 'height')))
            SCREEN.blit(new_high_text, new_high_rect)
        
        high_score_text = self.font_small.render(f"High Score: {self.high_score}", True, BLACK)
        high_score_rect = high_score_text.get_rect(center=(WIDTH//2, HEIGHT//2 + get_scaled_value(20, 'height')))
        SCREEN.blit(high_score_text, high_score_rect)
        
        # Restart instructions
        restart_text = self.font_small.render("Mar Jaa Lavde", True, BLACK)
        restart_rect = restart_text.get_rect(center=(WIDTH//2, HEIGHT//2 + get_scaled_value(80, 'height')))
        SCREEN.blit(restart_text, restart_rect)

    def draw_game(self):
        # Draw game objects
        self.bird.draw()
        for pipe in self.pipes:
            pipe.draw()
        
        # Score
        score_text = self.font_medium.render(str(self.score), True, BLACK)
        score_rect = score_text.get_rect(center=(WIDTH//2, get_scaled_value(50, 'height')))
        
        # Score background
        padding = get_scaled_value(10)
        pygame.draw.rect(SCREEN, WHITE, 
                        (score_rect.x - padding, score_rect.y - padding//2, 
                         score_rect.width + 2*padding, score_rect.height + padding))
        pygame.draw.rect(SCREEN, BLACK, 
                        (score_rect.x - padding, score_rect.y - padding//2, 
                         score_rect.width + 2*padding, score_rect.height + padding), 
                         max(1, get_scaled_value(2)))
        
        SCREEN.blit(score_text, score_rect)

    def run(self):
        running = True
        while running:
            running = self.handle_events()
            
            if running:
                self.update_game()
                
                self.draw_background()
                
                if self.state == GameState.MENU:
                    self.draw_menu()
                elif self.state == GameState.PLAYING:
                    self.draw_game()
                elif self.state == GameState.GAME_OVER:
                    self.draw_game()
                    self.draw_game_over()
                
                pygame.display.flip()
                self.clock.tick(60)
        
        pygame.quit()
        sys.exit()

def main():
    game = Game()
    game.run()

if __name__ == "__main__":
    main()
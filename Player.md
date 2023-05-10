### class Player
Player Ship class which inherits from Ship class


1. The line of code `self.mask = pygame.mask.from_surface(self.ship_img)` creates a collision mask for the enemy ship based on its image. A collision mask is a `Mask` object that is used to detect collisions between two objects in a game. The `from_surface` method of the `pygame.mask` module creates a `Mask` object from a given image `Surface`.

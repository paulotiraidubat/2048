rgba(68, 0, 0, 0.53)
#include <SDL3/SDL.h>
#include <stdio.h>
#define MAX_SIZE 10
#include <time.h>
#include <stdlib.h>
#include <stdbool.h>
#define WINDOW_WIDTH 800
#define WINDOW_HEIGHT 600
#define SDL_MAIN_HANDLED

typedef struct {
    int value,Statut;
} Case;
typedef struct {
    Case grid[MAX_SIZE][MAX_SIZE];
    int size;
    int score;
} Game;
void init_game(Game *game){
    for (int lignes = 0; lignes<game->size;lignes++){
        for (int colonnes = 0; colonnes<game->size;colonnes++){
            game->grid[lignes][colonnes].value = 0;
            //game.grid[lignes][colonnes].x = lignes;
            //game.grid[lignes][colonnes].y = colonnes;
        }
    }
}
void init_statut(Game *game){
    for (int i = 0;i<game->size;i++){
        for (int j = 0; j<game->size;j++){
            game->grid[i][j].Statut = 0;
        }
    }
}
void spawnCase(Game game){
    int xxx,yyy;
    xxx = rand()%game.size;
    yyy = rand()%game.size;
    if (game.grid[xxx][yyy].value == 0){
        game.grid[xxx][yyy].value = (rand()%2+1)*2;
    }
}

void modifierValue(Game game,int newValue,int x,int y){
    game.grid[x][y].value = newValue;
}
void addition(Game game,int x,int y,int a,int b){
    if (game.grid[x][y].Statut==0 && game.grid[x][y].Statut==0){
    game.grid[x][y].Statut = 1;
    game.grid[x][y].value *= 2;
    game.grid[a][b].value = 0;
    game.score += game.grid[x][y].value * 2;
    }
}
void gauche(Game game){
    int a;
    for (int y = 0;y<game.size;y++){
        for (int x = 1;x<game.size;x++){
                a = x;
            while(game.grid[a-1][y].value == 0 && a != 0){
                game.grid[a-1][y].value = game.grid[x][y].value ;
                game.grid[a][y].value = 0;
                a -= 1;
            }
            if (game.grid[a][y].value == game.grid[a-1][y].value){
                addition(game ,a,y,a-1,y);
            }
        }
    }

}
void droite(Game game){
    int a;
    for (int y = 0;y<game.size;y++){
        for (int x = game.size-1;x>0;x--){
                a = x;
            while(game.grid[a+1][y].value == 0 && a != game.size){
                game.grid[a+1][y].value = game.grid[x][y].value ;
                game.grid[a][y].value = 0;
                a += 1;
            }
            if (game.grid[a][y].value == game.grid[a+1][y].value){
                addition(game ,a,y,a+1,y);
            }
        }
    }

}
void haut(Game game){
    int a;
    for (int x = 0;x<game.size;x++){
        for (int y = 1;y<game.size;y++){
                a = y;
            while(game.grid[x][a-1].value == 0){
                game.grid[x][a-1].value = game.grid[x][y].value ;
                game.grid[x][a].value = 0;
                a -= 1;
            }
            if (game.grid[x][y].value == game.grid[x][a-1].value){
                addition(game ,x,a,x,a-1);
            }
        }
    }

}
void bas(Game game){
    int a;
    for (int x = 0;x<game.size;x++){
        for (int y = game.size - 1 ;y>0;y++){
                a = y;
            while(game.grid[x][a+1].value == 0){
                game.grid[x][a+1].value = game.grid[x][y].value ;
                game.grid[x][a].value = 0;
                a += 1;
            }
            if (game.grid[x][y].value == game.grid[x][a+1].value){
                addition(game ,x,a,x,a+1);
            }
        }
    }

}

typedef enum {
    MENU_PLAY,
    MENU_OPTIONS,
    MENU_QUIT,
    MENU_COUNT
} MenuItem;

typedef struct {
    SDL_FRect rect;
    const char* text;
    SDL_Color color;
    SDL_Color hoverColor;
    bool hovered;
} Button;

typedef struct {
    SDL_Window* window;
    SDL_Renderer* renderer;
    Button buttons[MENU_COUNT];
    MenuItem selectedItem;
    bool running;
} GameMenu;

// Initialisation du menu
bool InitMenu(GameMenu* menu) {
    if (!SDL_Init(SDL_INIT_VIDEO)) {
        printf("Erreur SDL_Init: %s\n", SDL_GetError());
        return false;
    }

    menu->window = SDL_CreateWindow("Menu du jeu", WINDOW_WIDTH, WINDOW_HEIGHT, 0);
    if (!menu->window) {
        printf("Erreur SDL_CreateWindow: %s\n", SDL_GetError());
        return false;
    }

    menu->renderer = SDL_CreateRenderer(menu->window, NULL);
    if (!menu->renderer) {
        printf("Erreur SDL_CreateRenderer: %s\n", SDL_GetError());
        return false;
    }

    // Configuration des boutons
    const char* labels[] = {"JOUER", "OPTIONS", "QUITTER"};
    float buttonWidth = 300.0f;
    float buttonHeight = 60.0f;
    float startY = 200.0f;
    float spacing = 80.0f;

    for (int i = 0; i < MENU_COUNT; i++) {
        menu->buttons[i].rect.x = (WINDOW_WIDTH - buttonWidth) / 2.0f;
        menu->buttons[i].rect.y = startY + i * spacing;
        menu->buttons[i].rect.w = buttonWidth;
        menu->buttons[i].rect.h = buttonHeight;
        menu->buttons[i].text = labels[i];
        menu->buttons[i].color = (SDL_Color){100, 100, 200, 255};
        menu->buttons[i].hoverColor = (SDL_Color){150, 150, 255, 255};
        menu->buttons[i].hovered = false;
    }

    menu->selectedItem = MENU_PLAY;
    menu->running = true;

    return true;
}
bool IsPointInRect(float x, float y, SDL_FRect* rect) {
    return x >= rect->x && x <= rect->x + rect->w &&
           y >= rect->y && y <= rect->y + rect->h;

void HandleEvents(GameMenu* menu) {
    SDL_Event event;

    while (SDL_PollEvent(&event)) {
        switch (event.type) {
            case SDL_EVENT_QUIT:
                menu->running = false;
                break;

            case SDL_EVENT_MOUSE_MOTION: {
                float mouseX = event.motion.x;
                float mouseY = event.motion.y;

                for (int i = 0; i < MENU_COUNT; i++) {
                    menu->buttons[i].hovered = IsPointInRect(mouseX, mouseY, &menu->buttons[i].rect);
                }
                break;
            }

            case SDL_EVENT_MOUSE_BUTTON_DOWN:
                if (event.button.button == SDL_BUTTON_LEFT) {
                    float mouseX = event.button.x;
                    float mouseY = event.button.y;

                    for (int i = 0; i < MENU_COUNT; i++) {
                        if (IsPointInRect(mouseX, mouseY, &menu->buttons[i].rect)) {
                            menu->selectedItem = i;

                            switch (i) {
                                case MENU_PLAY:
                                    printf("Lancement du jeu...\n");
                                    // Lancez votre jeu ici
                                    break;
                                case MENU_OPTIONS:
                                    printf("Options...\n");
                                    // Ouvrez le menu des options
                                    break;
                                case MENU_QUIT:
                                    menu->running = false;
                                    break;
                            }
                        }
                    }
                }
                break;

            case SDL_EVENT_KEY_DOWN:
                switch (event.key.key) {
                    case SDLK_UP:
                        menu->selectedItem = (menu->selectedItem - 1 + MENU_COUNT) % MENU_COUNT;
                        break;
                    case SDLK_DOWN:
                        menu->selectedItem = (menu->selectedItem + 1) % MENU_COUNT;
                        break;
                    case SDLK_RETURN:
                    case SDLK_SPACE:
                        switch (menu->selectedItem) {
                            case MENU_PLAY:
                                printf("Lancement du jeu...\n");
                                break;
                            case MENU_OPTIONS:
                                printf("Options...\n");
                                break;
                            case MENU_QUIT:
                                menu->running = false;
                                break;
                        }
                        break;
                    case SDLK_ESCAPE:
                        menu->running = false;
                        break;
                }
                break;
        }
    }
}

void DrawRoundedButton(SDL_Renderer* renderer, SDL_FRect* rect, SDL_Color color) {//faire un rectangle arrondi sipmle
    SDL_SetRenderDrawColor(renderer, color.r, color.g, color.b, color.a);
    SDL_RenderFillRect(renderer, rect);
    //bordure
    SDL_SetRenderDrawColor(renderer, 255, 255, 255, 255);
    SDL_RenderRect(renderer, rect);
}
void RenderMenu(GameMenu* menu) {
    // Fond d'écran
    SDL_SetRenderDrawColor(menu->renderer, 20, 20, 40, 255);
    SDL_RenderClear(menu->renderer);

    // Titre
    SDL_FRect titleRect = {250, 80, 300, 80};
    SDL_SetRenderDrawColor(menu->renderer, 200, 200, 50, 255);
    SDL_RenderFillRect(menu->renderer, &titleRect);

    // Dessiner les boutons
    for (int i = 0; i < MENU_COUNT; i++) {
        SDL_Color color = menu->buttons[i].hovered || (i == menu->selectedItem)
                         ? menu->buttons[i].hoverColor
                         : menu->buttons[i].color;

        DrawRoundedButton(menu->renderer, &menu->buttons[i].rect, color);

        // Indicateur de sélection (navigation clavier)
        if (i == menu->selectedItem) {
            SDL_FRect indicator = {
                menu->buttons[i].rect.x - 20,
                menu->buttons[i].rect.y + menu->buttons[i].rect.h / 2 - 10,
                10, 20
            };
            SDL_SetRenderDrawColor(menu->renderer, 255, 255, 0, 255);
            SDL_RenderFillRect(menu->renderer, &indicator);
        }
    }

    SDL_RenderPresent(menu->renderer);
}

void CleanupMenu(GameMenu* menu) {
    if (menu->renderer) SDL_DestroyRenderer(menu->renderer);
    if (menu->window) SDL_DestroyWindow(menu->window);
    SDL_Quit();
}

int main(int argc, char* argv[]) {
    int nb_cases;
    srand(time(NULL));
demander_taille :
    printf("Veuillez entrez le nombre de cases.(3-%d)\n",MAX_SIZE);
    scanf("%d",&nb_cases);
    if (nb_cases < 3 || nb_cases > MAX_SIZE) {
        printf("Taille invalide !\n");
        goto demander_taille;
    }
    Game game;
    game.size = nb_cases;
    game.score = 0;
    init_game(&game);


         GameMenu menu = {0};

    if (!InitMenu(&menu)) {
        return 1;
    }

    // Boucle principale
    while (menu.running) {
        HandleEvents(&menu);
        RenderMenu(&menu);
        SDL_Delay(16); // ~60 FPS
    }

    CleanupMenu(&menu);
    return 0;
    }
    return 0;
}


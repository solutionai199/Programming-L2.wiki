# Functions 
**window.onload:** <br>
//defines major variables for the game <br>
**mainloop:** <br>
//runs 50 times per second <br>
//holds the main code for game including menu, selection screens and the single player and two player modes <br>
//all this code is separated into functions making it more efficient and cleaner <br>
**gameSetup:** <br>
//sets up the games important variables and behaviours of game <br>
**singlePlayerRun:** <br>
//when the player selects singleplayer through the menu buttons this function will run, managing all the code required for the single-player mode <br>
**twoPlayerRun:** <br>
//same things as singleplayer expect some additional code that is needed in order for the two player mode to operate <br>
**menuButtons:** <br>
//the first screen the player sees, allowing them to navigate through different game modes and selection screens <br>
**singlePlayerSelection:** <br>
//when the player clicks onto the single player button, this function will run showing another screen that allows them to change difficulty and such <br>
**twoPlayerSelection:** <br>
//same thing as singlePlayerSelection <br>
**instructionSelection:** <br>
//same concept as previously discussed <br>
**backButton:** <br>
//code for the back button on each of the selection screens, allowing for a more easier and user-friendly game design <br>
**startButton:** <br>
//this function will actually start the game once the player clicks the button in the selection screens <br>
**startTwoPlayer:** <br>
//sets most of the main variables for two player to true, then setting main menu to false <br>
**startSinglePlayer:** <br>
//same as above <br>
**startPos1:** <br>
//sets the starting position for player 1 when gamestart is true <br>
**startPos2:** <br>
//same thing but for player 2 <br>
**startPos3:** <br>
//same again expect it is for the bot <br>
**loadImages:** <br>
//loads all of the images required for the game into an array, allowing for easy access to everyone <br>
**makeBall:** <br>
//defines the fundamental variables for pushing a new ball, only pushes two balls when the gamemode is selected <br>
**ballMove:** <br>
//for each loop that handles all of the ball's movement in-game including speed, friction, bouncing and the edge of canvas bounces <br>
**ballCollisions:** <br>
//a vital function in the game that controls all of the ball collisions with player 1, 2 and bot <br>
**playerCollisions:** <br>
//another important function that is centered around how the players come into contact with each other <br>
//includes wall collisions, stacking, pushing and 'stopping' collisions <br>
**botMove:** <br>
//ai movement for the bot depending on the difficulty selected by the player <br>
**playerMove**: <br>
//enables horiztonal movement for player 1 <br>
**player2Move:** <br>
//enables horizontal movement for player 2 <br>
**playerGravity:** <br>
//applys the physics of gravity onto the player <br>
**player2Gravity:** <br>
//applys the physics of gravity onto player 2 <br>
**playerJump:** <br>
//jumping feature for player 1 that relates to gravity and ground that operates by mainpulating the player's ypos <br>
**player2Jump:** <br>
//jumping feature for player 2 that relates to gravity and ground that works by changing the player's ypos <br>
**scoring:** <br>
//detects when the ball is inside the parameters of the goals and then changes the player's score and then starting the resetGame function <br>
**resetGame:** <br>
//once the ball has been scored it will reset everything to the starting positions and then enforce a countdown and then the game is underway again <br>
**gameEnd:** <br>
//depending on what gamemodes and game variants the player chose, it will end the game based on those and set the player back to menu screen <br>
**startGameTimer:** <br>
//countdown at the start of the game which displays the score and objective to the player <br>
**keyPressed:** <br>
//detects when player presses keys related to game and then changes them to true <br>
//also handles detecting what keys the player is typing for the username system <br>
**keyReleased:** <br>
//once the key has been released this function will change the corresponding key to false <br>
**mouseAction:** <br>
//code for setting up mouse properties <br>
**colorRect:** <br>
//draws rectangle gets x,y,w,h, color <br>
**drawText:** <br>
//function for enabling drawing text on canvas (x,y,t,f,c,d) <br>
**drawPlayer:** <br>
//draws the players dimensions onto canvas including it's sprite image, (src,x,y,w,h) <br>
**drawPlayer2:** <br>
//same as player 1 <br>
**drawBot:** <br>
//again, same as above <br>
**drawGround:** <br>
//draws the ground level that the players stand on (x,y,w,h,c) <br>
**drawBall:** <br>
//draws the ball with (x,y,r,c) setup by a beginning path, arc, fillstyle, fill and then closing path <br>
**drawImage:** <br>
//draws the images onto canvas (src,x,y,w,h) <br>

# Variables

        var canvas, ctx;
        var mousePos = mouseAction(evt);
        var rect = canvas.getBoundingClientRect();
        var root = document.documentElement;


        //physics
        var gravity = 0.1;
        var gravity2 = 0.1;
        var bounce = 0.6;
        var friction = 0.1;
        var jumpForce = -30;
        var jumping = false;
        var jumping2 = false;
        var kickspeed = 4.5;
        var normalSpeed = 3.5;
        var stacking = false;
        var stacking2 = false;
        var pushingRight = false;
        var pushingLeft = false
        var pushing2Left = false;
        var pushing2Right = false;
        var stopped = false
        var p1LW = false;
        var p1RW = false;
        var p2LW = false;
        var p2RW = false;
        var temp1 = false;
        var temp2 = false;
        var minBallXspeed = 1.5;

        //ground variables
        var groundYpos = 0;
        var groundXpos = 0;
        var groundWidth = 0;
        var groundLength = 0;

        //controls for players

        //player 1
        var aKeyPressed = false;
        var dKeyPressed = false;
        var wKeyPressed = false;
        var sKeyPressed = false;

        //player 2
        var leftKeyPressed = false;
        var rightKeyPressed = false;
        var upKeyPressed = false;
        var downKeyPressed = false;

        //game variables
        var mouseX, mouseY;
        var mouseDown = 0;
        var startingPos = true;
        var startingPos2 = true;
        var startingPos3 = true;
        var gameStart = false;
        var singlePlayer = false;
        var twoPlayer = false;
        var gameFinished = false;
        var startGame = false;
        var startOfGame = true;
        var count = -1;
        var score1 = 0;
        var score2 = 0;
        var leftGoalScored = false;
        var rightGoalScored = false;
        var goalScored = false;
        var goalScored2 = false;
        var startRestartCount = false;
        var reset = false;
        var resetCount = 50;
        var endGameCount = 110;
        var runOnce = true;
        
        //difficulty and game type
        var gamemodesCount = 0;
        var gameVariantsCount = 0;
        var difficultyCount = 0;
        var buttonTest = false;

        // menu buttons
        var mainMenu = true;
        var singlePlayerSelect = false;
        var twoPlayerSelect = false;
        var instructionsSelect = false;
        var backButtonClicked = false;

        //button coordinates
        let buttonXposLeft = canvas.width / 2.82;
        let buttonXposRight = canvas.width / 1.574;
        let buttonYposTop = canvas.height / 2.78;
        let buttonYposBot = canvas.height / 2.262;
        let button2YposTop = canvas.height / 2.035;
        let button2YposBot = canvas.height / 1.742;
        let button3YposTop = canvas.height / 1.603;
        let button3YposBot = canvas.height / 1.415;

        //difficulty button coordinates
        let difficultyLeft = canvas.width / 4.54;
        let difficultyRight = canvas.width / 4.11;
        let difficultyTop = canvas.height / 1.771;
        let difficultyBot = canvas.height / 1.67;

        //gameplay button coordinates
        let gameplayLeft = canvas.width / 1.735;
        let gameplayRight = canvas.width / 1.668;
        let gameplayTop = canvas.height / 1.771;
        let gameplayBot = canvas.height / 1.67;

        //sqaure buttons coordniates
        let squareLeft = canvas.width / 2.54;
        let squareRight = canvas.width / 2.395;
        let squareTop = canvas.height / 2.14;
        let sqaureBot = canvas.height / 2;
        let square2Top = canvas.height / 1.935;
        let square2Bot = canvas.height / 1.815;

        //back button coordinates
        let backButtonLeft = canvas.width / (12 * 6);
        let backButtonRight = canvas.width / 7.2;
        let backButtonTop = canvas.height / (12 * 2.4);
        let backButtonBot = canvas.height / 10.65;

        //start button coordinates
        let startButtonLeft = canvas.width / 2.6;
        let startButtonRight = canvas.width / 1.72;
        let startButtonTop = canvas.height / 1.417;
        let startButtonBot = canvas.height / 1.291;

        //bot movement variables
        let count = 0;
        let tempx = JSON.parse(JSON.stringify(Element.x)); //clones objects value to ensure there are no bugs with fundamentals
        let tempy = JSON.parse(JSON.stringify(Element.y));
        let tempballYspeed = JSON.parse(JSON.stringify(Element.ballYspeed));
        let tempballXspeed = JSON.parse(JSON.stringify(Element.ballXspeed));

        //goals coordiantes
        let goalLeft = canvas.width / (80 * 10);
        let goalRight = canvas.width / 7.54;
        let goal2Left = canvas.width / 1.156;
        let goal2Right = canvas.width / 1;
        let goalTop = canvas.height / 1.65;
        let goalBot = canvas.height / 1.159274194;

        //prompts 
        var maxLength = 15;
        var name = prompt("What is your name?", 'Naruto') //prompt asks for user name
        while (name.length < 2 || name.length > maxLength || name == 'null') {
            alert("Please type a valid name"); //if the user types a name that is less than 2 characters or doesn't type anything it will reprompt them 
            name = prompt("What's your name?");
        }
        
# Arrays

        //player 1
        player = {
            playerXpos: 0,
            playerYpos: 0,
            PLAYER_SIZE: 40,
            playerXspeed: 3.5,
            playerYspeed: 5,
        }

        //player 2
        player2 = {
            player2Xpos: 0,
            player2Ypos: 0,
            PLAYER2_SIZE: 40,
            player2Xspeed: 3.5,
            player2Yspeed: 5,
        }
        
        //bot
        bot = {
            botXpos: 0,
            botYpos: 0,
            BOT_SIZE: 40,
            botXspeed: 3.5,
            botYspeed: 5,
        }

        var balls = [];
        var name = [
            ['Naruto'],
            []
        ];
        imgs = [];
        var gamemodes = ['First to Seven', 'Golden Goal'];
        var gameVariants = ['Regular', 'Two Balls'];
        var gameDifficulty = ['Easy', 'Hard'];
        let container = [];
        let container2 = JSON.parse(JSON.stringify(container));

# Constants

        //player 1
        const A_KEY = 65;
        const D_KEY = 68;
        const W_KEY = 87;
        const S_KEY = 83;
     
        //player 2
        const LEFT_KEY = 37;
        const RIGHT_KEY = 39;
        const UP_KEY = 38;
        const DOWN_KEY = 40;

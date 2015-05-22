## S.T.A.R. 1
Situation
At first I had to start development the game. To do this I needed at first to imagine my game, to come up with the most basic vision of it. And what can be more basic than a chessboard?
Task
So I had to figure out how to realize the chessboard. It had to be something simple – and lightweight. At first I planned to implement the AI in my game – and after I got familiar with how chess AI algorithms work I understood that I will need to have keep only one chessboard (or game position in other words) in memory but many of them.
Action
I found the simplest and the most logical and lightweight to realize chessboard. I decided to make it as a simple 8x8 2D (two-dimension) array of Sbyte (signed byte) values. Every of that array cells has its own value – 0 if it is empty, 1 if there is a White Pawn, 2 if there is White Knight and so on. All White pieces had affirmative values and all Black pieces – negative. I also made indexer for my Chessboard class – that would return a value based on the default chess coordinates (a-h, 1-8, so chess square has coordinates like e7, d4 etc).
Result
My Chessboard objects turned out to be very lightweight, logical and convenient for development.
 
## S.T.A.R. 2
Situation
After I made Chessboard class I had to started working on the implementing of the game rules.
Task
I had to create rules for all chess pieces – 6 White, and 6 Black! I was still planning to make AI  and that meant that those chess rules had to be compatible with the chess AI algorithms – most of them are based on the famous MinMax algorithm.
Action
So I decided to develop a method GetPossiblePositions() for ALL chess pieces. This method would get a Chessboard and piece coordinates as arguments, and would return List of ALL possible positions that can theoretically be after ALL possible moves made by this specific piece in this current position. (Usually only 5-10 positions, but sometimes can be up to 27).
Result
I managed to do effective, convenient and logical way to check game rules for piece moves.
## S.T.A.R. 3
Situation
The main aim in the chess is to protect your king and to attack (checkmate) enemy king. So I had to implement this – checks and checkmates.
Task
I had to do not only direct checks and checkmates to the king, but also control that after ANY piece move the king of same color IS NOT under attack. This had to be checked before ANY move.
Action
So I added a method IsSafe() for White and Black king classes. This method gets chessboard, than finds your king and than checks if king is under check. Simple as that. Then it returns Boolean. I also made ALL  GetPossiblePositions() to call this method.
Result
So positions where king of same color is under check will be simply not returned by the GetPossiblePositions(). IsSafe() method also was used by me later, when I needed to check if Game is still being played (if there still are moves which can be made).
## S.T.A.R. 4
Situation
After I finished making on the game rules and checks, I had to start working on the moves.
Task
I decided that chess moves will be realized using official FIDE notation – as strings. So I had to create functions MakeWhiteMove() and MakeBlackMove() which would get chessboard, move in FIDE notation and return the chessboard AFTER the move
Action
I had to create additional class FIDEnotation to implement those two functions. At first the move string would be checked for formatting – if it really is a move in FIDE notation- then method would check if that move can be performed right now. If it cannot the method would throw Exception.
Result
I successfully realized MakeWhiteMove() and MakeBlackMove() methods, as well as many auxiliary methods and Square struct.
## S.T.A.R. 5
Situation
When I started working on the Desktop User Interface I understood that I have to start from simple – representation of the my chessboard.
Task
I had to realize a Method DrawChessBoard() in Winforms that would actually draw a graphical chessboard using my Chessboard object.
Action
I decided to use pictureboxes to implement this. So at first I started searching for nice chess icons – and found a very nice site http://www.virtualpieces.net/ which offers many different chess icons. Owner of the site stated that his icons can be used in any non-commercial software – but only with his permission. So I contacted him, got permission and after that started developing my function.
At first my method creates PictureBox with the Chessboard image and then it starts loop and creates more PictureBoxes for EVERY piece on the board. As I use WinForms Transparency those images look very nice and natural on the board.
Result
I have very quick, convenient and pretty implementation  of the graphical chessboard.


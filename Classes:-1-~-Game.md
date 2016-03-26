# Game

Based on the POM.xml file, the main class of the project is the Game class. Classes are ordered in the wiki based on appearance order in the flow of program execution.

## Fields
    public static final int SCREEN_WIDTH = 800;
    public static final int SCREEN_HEIGHT = 600;

    public static final int TILE_SIZE = 32;
These fields are self-explanatory.

## main()
    public static void main(String[] args) {
        Bootstrap.runAsApplication(new Game("Dune II - The Maker"), SCREEN_WIDTH, SCREEN_HEIGHT, false);
    }
The main method runs the [Bootstrap.runAsApplication()](http://slick.ninjacave.com/javadoc/org/newdawn/slick/util/Bootstrap.html) method from the Slick2D util library. The first argument is a newly instantiated Game with the title "Dune II - The Maker", the second and third arguments are the width and height, and the final argument is a flag setting the fullscreen option to false.

## Game() Constructor
    public Game(String title) {
        super(title);
    }
The Game class extends the [StateBasedGame](http://slick.ninjacave.com/javadoc/org/newdawn/slick/state/StateBasedGame.html) class from the Slick2D library. The constructor simply sets the title of the game. 

## initStatesList()
    public void initStatesList(GameContainer container) throws SlickException {
        ImageRepository imageRepository = new ImageRepository();
        DuneTerrainFactory terrainFactory = new DuneTerrainFactory(
                new Theme(
                        imageRepository.loadAndCache("sheet_terrain.png"),
                        TILE_SIZE
                )
        );

        container.setVSync(false);

        PlayingState playingState = new PlayingState(
                container,
                terrainFactory,
                imageRepository,
                new Shroud(
                    imageRepository.loadAndCache("shroud_edges.png"),
                        TILE_SIZE
                ),
                TILE_SIZE
        );

        addState(playingState);
    }
I think something internally in the Slick2D StateBasedGame class eventually calls initStatesList(), which is overridden by our Game class. The initStatesList() is passed the GameContainer (called container here).

First, an [ImageRepository](https://github.com/josh-stevens/dune2themaker4j/wiki/Classes:-2-~-ImageRepository) is created. 

Then a [DuneTerrainFactory](https://github.com/josh-stevens/dune2themaker4j/wiki/Classes%3A-4-~-DuneTerrainFactory) is created by passing it a newly created [Theme](https://github.com/josh-stevens/dune2themaker4j/wiki/Classes:-3-~-Theme) which is passed two arguments: a terrain spritesheet loaded via the ImageRepository, and the constant Tile Size (set to 32 for this project).

The game container sets vertical sync to True. I haven't noticed any changes when setting vertical sync to False, so I'm not sure what this accomplishes.

A new PlayingState is instantiated and is passed the container, the terrain factory, the image repository, a newly instantiated Shroud (which is passed a spritesheet of the fog of war edges, along with the Tile Size), and the Tile Size.

The playingState is then passed to the addState() function of the [StateBasedGame](http://slick.ninjacave.com/javadoc/org/newdawn/slick/state/StateBasedGame.html) parent.
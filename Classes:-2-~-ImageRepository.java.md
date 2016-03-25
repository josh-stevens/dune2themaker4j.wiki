# ImageRepository.java

Responsible for retrieving images, wraps the instantiation of [Image](http://slick.ninjacave.com/javadoc/org/newdawn/slick/Image.html) objects from Slick. Using the loadAndCache method will first try to fetch from cache before loading a new image.

## Fields
    private Map<String, Image> imagesPerPath = new HashMap<>();
This is the cache which associates image pathname strings with their associated Slick2D Image objects.

## loadAndCache()
    public Image loadAndCache(String path) {
        if (!imagesPerPath.containsKey(path)) {
            imagesPerPath.put(path, load(path));
        }
        return imagesPerPath.get(path);
    }
This first checks to see if the image already exists in the cache. If not, the load() method is called using the image pathname string, and the pathname string is placed as a new key in the cache, with the value being the Image object returned from load(). Once the image is placed in the cache (or verified to already be in the cache), the function returns the Image object from the cache.

## load()
    public Image load(String path) {
        try {
            return new Image(path);
        } catch (SlickException e) {
            throw new CannotLoadImageException(e);
        }
    }
This method is called by the loadAndCache method when it encounters an image not yet placed in the cache. This method attempts to instantiate a new Slick Image object from the image pathname string provided. If the operation fails, the method throws a CannotLoadImageException (which is just a special type of RuntimeException defined in the graphics package of this project).

## createImage()
    public Image createImage(Vector2D dimensions) throws SlickException {
        return new Image(dimensions.getXAsInt(), dimensions.getYAsInt());
    }
This method returns a new empty Image object with the given dimensions. It is called by the init() method of PlayingState.
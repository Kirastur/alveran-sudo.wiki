This plugin has a simple API. The API can be used to call Alveran from other plugins.

## Maven
Before you can use the API, you must first include the _Alveran_ Artifact into your plugin build. For this you must add the following lines to your _pom.xml_ file.

    <repositories>
        ....
        <!-- This adds the Polarwolf repository to the build -->
        <repository>
            <id>polarwolf-repo</id>
            <url>https://polarwolf.de/mvn-repo/</url>
        </repository>
        ....
    </repositories>

    <dependencies>
        ....
        <!--This adds Alveran to the build -->
        <dependency>
            <groupId>de.polarwolf</groupId>
            <artifactId>Alveran</artifactId>
            <version>2.0</version>
            <scope>provided</scope>
        </dependency>
        ....
    </dependencies>

## Provider
To use the AlveranAPI, you must fetch the AlveranAPI-Object first.

    AlveranAPI alverabAPI = AlveranProvider.getAPI();

With this API-Object you can execute all functions as described in the following chapter.

## API
The API delivers the following functions:

    public boolean canPlayerExecuteCommand()
    public boolean isDebug()
    public void reload() throws AlveranException
    public String getText(Message message, CommandSender sender)
    public String getLocalizedExceptionText(AlveranException e, CommandSender sender)
    public boolean isPlayerBlessed(Player player)
    public int performBlessing(World world) throws AlveranException
    public boolean unblessPlayer(Player player) throws AlveranException
    public boolean isDisabled()

## Example
To start an Alveran blessing (same as the `/alveran` command) you can use the following code:

    AlveranAPI alveranAPI = AlveranProvider.getAPI();
    alveranAPI.performBlessing(Bukkit.getWorld("world"));


# Trackable
A Trackable is an object that stores data intended to be updated and saved to a MySQL database. Trackables will only send MySQL commands when they are marked dirty.
Trackables will only be marked dirty if a TrackableValue it contains is updated and notifies the TrackingHandler.

That was a lot of word salad, put it simply:
* Trackables are a form of data serialization handling.
* TrackableValues are values that Trackables can serialize.
* Trackable serialization is handled by a TrackingHandler.

By default, the Lib already provides a TrackingHandler to all Trackables known as the DefaultTrackingHandler. Its unlikely you'll ever need to touch this but if you need to do so, you can provide your own implementation by modifying Trackable.handler.

### Trackable implementation
Say we want to create a Ticket object that gets stored to a database of tickets. Here's how we'd do that.
```java
public class Ticket extends Trackable<Ticket> {
    private static final Ticket TEMPLATE = new Ticket();
    public static String tablename = "tickets";
    public TrackableObject<Integer> id = add(new TrackableObject<>("id",()->-1,this));
    public TrackableObject<String> name = add(new TrackableObject<>("name",()->"",this));
    public TrackableObject<MediumText> issue = add(new TrackableObject<>("issue",()->new MediumText(""),this));

    public TrackableEnum<TicketStatusType> status = add(new TrackableEnum<>("status",()->TicketStatusType.OPEN,this));
    public TrackableObject<UUID> creatorString = add(new TrackableObject<>("creator",()->"",this));
    public TrackableObject<Date> createdDate = add(new TrackableObject<>("createdDate",()->new Date(),this));
    public TrackableObject<Date> closedDate = add(new TrackableObject<>("closedDate",()->null,this,Date.class));
    public TrackableObject<UUID> claimedBy = add(new TrackableObject<>("claimedBy",()->null),this,UUID.class));
    //Used for SQL initialization.
    public Ticket(){}

    //Used only for creation.
    public Ticket(UUID creatorID){
        super();
        this.id.setWithoutUpdate(getNewIntID(tablename));
        this.creatorString.setWithoutUpdate(creatorID);
    }

    @Override
    public SQLCommand getSQLUpdateCommand() {
        return SQLCommands.UPDATEINLOCATIONWHERE(dirtyMap, SQLCommandPart.of(tablename), new SQLBooleanVariable(new SQLCommandPart("id"), new SQLVariable(id)));
    }

    public static SQLCommand getSQLSelectWhereCommand(SQLBooleanVariable bool){
        return SQLCommands.SELECTVARSFROMLOCATIONWHERE(TEMPLATE.sqlVarList(), SQLCommandPart.of(tablename), bool);
    }
    public static List<Ticket> getAllTickets() {
        return Trackable.objectsFromSQL(SQLCommands.SELECTVARSFROMLOCATION(TEMPLATE.sqlVarList(), new SQLCommandPart(tablename)), Ticket::new);
    }
    public static Ticket getTicketOfId(int id) {
        return Trackable.objectFromSQL(SQLCommands.SELECTVARSFROMLOCATIONWHERE(TEMPLATE.sqlVarList(), new SQLCommandPart(tablename), new SQLBooleanVariable(SQLCommandPart.of(TEMPLATE.id.name), new SQLVariable(id))), Ticket::new);
    }

    public static List<Ticket> getAllOpenTickets() {
        return Trackable.objectsFromSQL(SQLCommands.SELECTVARSFROMLOCATIONWHERE(TEMPLATE.sqlVarList(), new SQLCommandPart(tablename), OPEN), Ticket::new);
    }
}
```
Ok, but that's a lot of code, what the hell is going on?
* First we need to create the field: String tablename = "MYTABLE". This field MUST exist for Trackable to work.
* Second we add all our TrackableValues in the form of TrackableObjects and TrackableEnums. To do this you NEED to call add(TrackableValue) in order to ensure the Trackable knows the value exists.
* Next you'll need a default constructor, Trackable#objectFromSQL uses the constructor to create the Trackable instance.
* In the second constructor you'll notice that the TrackableValues' #setWithoutUpdate method is called, doing so is necessary to prevent an error. You'll also notice #getNewIntID is called which gets the next available integer ID from a datatable, assuming the primary identifying variable is an integer.
* Next we setup our MySQL commands.
* getSQLUpdateCommand() is the command that updates the Trackable in the Db. The SQLBooleanVariable must point to the primary identifier for your Trackable.
* The other commands below are examples of commands I created for the purpose of retrieval. I Highly suggest using Trackable#object(s)FromSQL as it is used to automatically retrieve a Trackable from the DB and instantiates it without the user needing to make a separate constructor.
* You may have noticed there is no presence of an insert command, this is because ViciousLib provides a decent amount of database automation logic which handles DB updating. The insert command will be called when you construct your Trackable and will use the "tablename" field you provided to do so.
* There are some limits to this system. For one, although you can add TrackableValues and Trackable will automatically create columns for them, you cannot change the type of TrackableValues without needing to manually change them on the database. This is just not yet implemented.
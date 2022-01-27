# Trackable
A Trackable is an object that stores data intended to be updated and saved to a MySQL database. Trackables will only send MySQL commands when they are marked dirty.
Trackables will only be marked dirty if a TrackableValue it contains is updated and notifies the TrackingHandler.

That was a lot of word salad, put it simply:
* Trackables are a form of data serialization handling.
* TrackableValues are values that Trackables can serialize.
* Trackable serialization is handled by a TrackingHandler.

By default, the Lib already provides a TrackingHandler to all Trackables known as the DefaultTrackingHandler. Its unlikely you'll ever need to touch this but if you need to do so, you can provide your own implementation by modifying Trackable.handler.

###Trackable implementation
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
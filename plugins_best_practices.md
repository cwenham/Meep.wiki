# Creating Plugins: Best Practices

## Keep it Asynchronous

When overriding HandleMessage, make it `async` like this:

    public override async Task<Message> HandleMessage(Message msg)

If you don't make use of any `await`-able functions, you can still run the body asynchronously with `Task.Run`, E.G.:

    public override async Task<Message> HandleMessage(Message msg)
    {
        return await Task.Run<Message>(() =>
        {
            MessageContext context = new MessageContext(msg, this);
            string sfLine = Smart.Format(From, context);

            Console.WriteLine(sfLine);

            return msg;
        });
    }

## Use Smart.Format and MessageContext for your attribute parameters

    using SmartFormat;

at the top, and in your code create a `new MessageContext(msg, this)` like above. This will give users a fantastic amount of flexibility to construct pipelines, because MessageContext will do the hard work of exposing convenience shortcuts like "cfg" and "fam" for you. 

I use "sf" as the Hungarian notation for strings that have been SmartFormatted so it's easier to understand and spot bugs when you read the code later.

## Parent and Name

Remember to set `DerivedFrom = msg` when creating a return message. And if you're overriding the `Pipeline` property you should also set the new message's `Name = this.Name` to keep it in the `fam`.

## Pay the ShippingAndHandling() and discard the nulls

And if you're overriding `Pipeline` you should also end with something like `Select(x => ShippingAndHandling(x)` or similar, such as the LINQ syntax:

    (your IObservable code here)
    let result = ShippingAndHandling(msg)
    where result != null
    select result;

The `ShippingAndHandling()` function does all the timing, tardy-warnings and deadline enforcement for you.

Always feel free to filter-out the nulls as a courtesy to the next module, just in case it isn't already making that check.
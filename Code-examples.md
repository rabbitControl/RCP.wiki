## Typical server usage 

```csharp
using RCP;

var Rabbit = new RCPServer();
Rabbit.AddTransporter(new WebSocketTransporter(9000));


// create a number parameter
var param = Rabbit.Root.CreateNumberParameter<float>();
//param now is of type NumberParameter<float> in group "Root"
//holds param.TypeDefinition of type NumberDefinition<float>
param.Label = "My Float";
param.Value = 0.5f;
param.Minimum = -1.0f;
param.Maximum = 1.0f;

// listen for value updates on the parameter
param.ValueUpdated = (p) => Log(p.Value);



var mySubGroup = Rabbit.Root.CreateGroup();
// move param from root-group to mySubGroup-group
mySubGroup.AddParameter(param);

// sends all changes to all clients
Rabbit.Update();


//update a parameter value
param.Value = 0.2f;
//update label
param.Label = "My better Float";
//update minimum
param.Minimum = 0f;

// sends all changes to all clients
Rabbit.Update();


// remove parameter from group
mySubGroup.RemoveParameter(param);
// send all changes to all clients
Rabbit.Update();


// remove group from rabbit (root-group)
Rabbit.Root.RemoveParameter(mySubGroup);
Rabbit.Update();


// cleanup
Rabbit.Dispose();
```

## Typical client usage
```csharp
using RCP;

var Carrot = new RCPClient(new WebSocketTransporter());

//add ui element 
Carrot.ParameterAdded = (p) =>
{
   //depending on incoming parameter create respective ui element
   //UI-object may hold the parameter internally. parameter-(Value)Update events would be handled inside UI
   var uip = new UI(p); // or similar
   UIParams.Add(p.Id, uip); // map for demonstration purpose only, not needed if updates are handled inside UI

   //listen for any parameter changes (may be done inside UI)
   p.Updated = (p) => 
   {
      var uip = UIParams[p.Id];
      uip.Label = p.Label;
      //...
   };

   //listen for any value changes (may be done inside UI)
   p.ValueUpdated = (p) =>
   {
      var uip = UIParams[p.Id];
      switch(p.Datatype)
      { 
          case Datatype.Float32: uip.Value = (float)p.Value; break;
          //...
      }
   };
};


Carrot.ParameterRemoved = (p) => 
{
   //remove UI matching p
   var uip = UIParams.Remove(p.Id);
   uip.Dispose();
};

Carrot.StatusChanged = (status, message) =>
{
  // e.g.:
  switch(status) {
     case NO_TRANSPORTER: /*show something*/ break;
     case NOT_CONNECTED: /*show something*/ break;
     case CONNECTED: Carrot.Initialize(); break;
     case VERSION_MISSMATCH: MessageBox.Show(message); break;
     case OK: /*nop*/ break;
  }
};

// connect to RabbitServer
try {
   Carrot.Connect("192.168.0.1", 9000);
} catch (Exception e) {
   // handle exceptions
}


// e.g. update a parameter (usually done via UI-Object)
UIParams[0].Parameter().Value = 1234;
Carrot.Update();



// cleanup
Carrot.Dispose();
```
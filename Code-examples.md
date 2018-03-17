## Typical server usage 

```csharp
using RCP;

var Rabbit = new RCPServer();
Rabbit.AddTransporter(new WebSocketTransporter(9000));


// listen for value updates on the parameter
Rabbit.ParameterValueUpdated = (p) => Log(p.Value);

// listen for any changes on the parameter
// some of the options of the parameter will be updated but since we don't know which ones, we'll have to take over all of them
Rabbit.ParameterUpdated = (p) => 
{
   //get application object from a list
   var appObj = AppObjects[p.Id];

   //update application object
   appObj.Label = p.Label; 
   //...
};


// create parameter
byte[] id = new byte[] {1};
var param = RCPFactory.CreateNumberParameter<float>(id);
//param now is of type NumberParameter<float>
//holds param.TypeDefinition of type NumberDefinition<float>
param.Label = "My Float";
param.Value = 0.5f;
param.Minimum = -1.0f;
param.Maximum = 1.0f;

var group = RCPFactory.CreateGroup(new byte[] {2});
group.AddParameter(param);

// add parameter to root-group
Rabbit.AddParameter(group);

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
group.RemoveParameter(param);
// send all changes to all clients
Rabbit.Update();


// remove group from rabbit (root-group)
Rabbit.RemoveParameter(group);
Rabbit.Update();


// cleanup
Rabbit.Dispose();
```

## Typical client usage
```csharp
using RCP;

var Carrot = new RCPClient();
Carrot.SetTransporter(new WebSocketTransporter("192.168.0.1", 9000));

//add ui element 
Carrot.ParameterAdded = (p) =>
{
   //depending on incoming parameter create respective ui element
   var uip = new UI...
   UIParams.Add(p.Id, uip);
};

//listen for any parameter changes
Carrot.ParameterUpdated = (p) => 
{
   var uip = UIParams[p.Id];
   uip.Label = p.Label;
   //...
};

//listen for any value changes
Carrot.ParameterValueUpdated = (p) =>
{
   var uip = UIParams[p.Id];
   switch(p.Datatype)
   { 
       case Datatype.Float32: uip.Value = (float)p.Value; break;
       //...
   }
};

Carrot.ParameterRemoved = (p) => 
{
  //remove UI matching p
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


// e.g. update a parameter
Carrot.GetParameter(id).Description = "new Description";
Carrot.GetParameter(id2).Label = "new Label";
Carrot.Update();



// cleanup
Carrot.Dispose();
```
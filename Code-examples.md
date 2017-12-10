## Typical server usage 

```csharp
using RCP;

RabbitServer Rabbit;

Rabbit = new RabbitServer();
Rabbit.AddTransporter(new WebSocketTransporter(9000));


uint id = 123;
var param = ParameterFactory.CreateNumberParameter<float>(id);
//param now is of type NumberParameter<float>
//holds param.TypeDefinition of type NumberDefinition<float>
param.Label = "My Float";
param.Value = 0.5f;
param.TypeDefinition.Minimum = -1.0f;
param.TypeDefinition.Maximum = 1.0f;

//expose parameter
Rabbit.AddParameter(param); //sends add to all clients

//update value
param.Value = 0.2f; //sends an update to all clients

//update label
param.Label = "My better Float"; //sends an update to all clients

//update typedefinition
param.TypeDefinition.Minimum = 0f; //sends an update to all clients

//listen for value changes on the parameter
param.ValueUpdated = (p) => Log(p.Value);

//listen for any changes on the parameter
//some of the options of the parameter will be updated but since we don't know which ones, we'll have to take over all of them
param.Updated = (p) => 
{
   //get application object from a list
   var appObj = AppObjects[p.Id];

   //update application object
   appObj.Label = p.Label; 
   //...
};

//listen for changes on the typedefinition
param.TypeDefinition.Updated = (p) => param.TypeDefinition.Minimum = p.TypeDefinition.Minimum;

//remove parameter
Rabbit.RemoveParameter(param);
```

## Typical client usage
```csharp
using RCP;

RabbitClient Carrot;

Carrot = new RabbitClient();
Carrot.SetTransporter(new WebSocketTransporter("192.168.0.1", 9000));

Carrot.ParameterAdded = (p) => 
{
   //create UI matching p
}; 

Carrot.ParameterRemoved = (p) => 
{
  //remove UI matching p
};

//listen for any parameter changes
Carrot.ParameterUpdated = (p) => 
{
   var uip = UIParams[p.Id];
   uip.Label = p.Label;
   //...
};

//listen for any value changes
Carrot.ParameterValueUpdated = (p, v) =>
{
   var uip = UIParams[p.Id];
   switch(p.TypeDefinition.Datatype)
   { 
       case Datatype.Float32: uip.Value = (float)v; break;
       //...
   }
};

//listen for any typedefinition changes
Carrot.TypeDefinitionUpdated = (p) => 
{
   var uip = UIParams[p.Id];
   switch(p.TypeDefinition.Datatype)
   { 
       case Datatype.Float32: uip.Minimum = ((NumberDefinition<float>)p.TypeDefinition).Minimum; break;
       //...
   }
};

//ask for initial parameters from server
Carrot.Connected = () => 
{ 
   //clear UI
   Carrot.Initialize();
};

Carrot.Disconnected = () => { //};
```
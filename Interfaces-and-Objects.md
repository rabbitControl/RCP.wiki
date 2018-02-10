## Interfaces:

### ServerTransporter:

void sendToOne(byte[] _data, Object _id); // send to all\n
void sendToAll(byte[] _data, Object _excludeId);

void received(byte[] _data, Object _id);

### ClientTransporter:

void send(byte[] _data);

void received(byte[] _data);

### ServerTransporterListner:
void received(byte[] _data, Object _id);


***


## Objects:

### RCPServer:

RCPServer(ServerTransporter transporter);

void dispose();

boolean addTransporter(ServerTransporter transporter);

boolean removeTransporter(ServerTransporter transporter);

boolean addParameter(Parameter param);

boolean updateParameter(Parameter param);

boolean removeParameter(Parameter param);

Parameter getParameter(int id);

void setUpdateListener(UpdateListener listener);


### RCPClient:
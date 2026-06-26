# greeter-grpc-server

## test

### call function
$ grpcurl -d '{"name":"Spring"}' -plaintext localhost:9090 Greeter.SayHello  
{  
  "message": "Hello 'Spring'"  
}  

### list server functions
$ grpcurl -plaintext localhost:9090 list  
Greeter  
grpc.health.v1.Health  
grpc.reflection.v1.ServerReflection  


## Protobuf
- created by Google in 2001
- facilitate evolution of data description versions (evolution)
- used mainly for RPC, but also to serialize data at rest (BigTable)
- automatic parse code generation in different programming languages (Java, C++, etc)
- open source version (proto2) released in 2008
- current major version, proto3, [released](https://github.com/protocolbuffers/protobuf/releases/tag/v3.0.0) in 2016

Example of message definitions in a `*.proto` file:
```
syntax = "proto2";

package tutorial;

option java_package = "com.example.tutorial";
option java_outer_classname = "AddressBookProtos";

message Person {
  required string name = 1;
  required int32 id = 2;
  optional string email = 3;

  enum PhoneType {
    MOBILE = 0;
    HOME = 1;
    WORK = 2;
  }

  message PhoneNumber {
    required string number = 1;
    optional PhoneType type = 2 [default = HOME];
  }

  repeated PhoneNumber phones = 4;
}

message AddressBook {
  repeated Person people = 1;
}
```

### Tag numbers
Tag numbers are the numbers that follow the definition of fields. They uniquely identify the field within a message description.
* Tag numbers ranging from 1 to 15 require one less by to encode than higher numbers, so use those tags for frequently used (required) fields and repeated fields. Leaving the higher numbers for optional fields, whenever possible.

### Modifiers

- required
- optional
- repeated

IMPORTANT: "required" is forever -> once a field is defined as "required", making it optional is very problematic. Old versions of parsers will throw errors if the field is not present. 

### Evolving the message description

These rules should always be followed while evolving the message description:

- you must not change the tag numbers of any existing fields.
- you must not add or delete any required fields.
- you may delete optional or repeated fields.
- you may add new optional or repeated fields but you must use fresh tag numbers (i.e. tag numbers that were never used in this protocol buffer, not even by deleted fields).

Protobuf X Json comparison on server-to-server and WebApp: https://auth0.com/blog/beating-json-performance-with-protobuf/ (code here https://github.com/brunokrebs/auth0-speed-test)


## gRPC
By default, gRPC uses Protobuf as a serialization mechanism, although it can use other data formats, like JSON.

gRPC defines the service methods in the *.proto file, like the message definitions:

```
service HelloService {
  rpc SayHello (HelloRequest) returns (HelloResponse);
}

message HelloRequest {
  string greeting = 1;
}

message HelloResponse {
  string reply = 1;
}
```

### Types of gRPC service methods:

1. **Unary RPCs**: 
```
rpc SayHello(HelloRequest) returns (HelloResponse){
}
```

2. **Server streaming RPCs**: 
```
rpc LotsOfReplies(HelloRequest) returns (stream HelloResponse){
}
```

3. **Client streaming RPCs**: 
```
rpc LotsOfGreetings(stream HelloRequest) returns (HelloResponse) {
}
```

4. **Bidirectional streaming RPCs**: 
```
rpc BidiHello(stream HelloRequest) returns (stream HelloResponse){
}
```


https://grpc.io

https://developers.google.com/protocol-buffers/docs/overview
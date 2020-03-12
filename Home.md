# SoapCore
Server side SOAP services for .NET Core.

TODO: #warning add logging if fault detail isnt data contract

Breaking changes:
MessageInspector.BeforeSendReply
originally it could modify the message before it was writtern to stream.
Then it was written to stream and statuscode
then filters were run. Basically in one part it acted as SoapFilter and in other as operationfilter

Probably write a filter between legacy inspecotor and message filter :)

## FAQ
Why dont' include HttpCOntext into filters? Because filters manipulate the messages, notthe underlaying transport protocol. Keep it independent

## Setup
Lorem ipsum

# Error flow
Faults vs exceptions.

## Short intro into faults
Not all languages have exceptions and so if something goes wrong in the server, it returns a fault message instead of expected response.

Faults differ slightly across SOAP versions, but generally have 

* A faultcode - a code that should be processable by a software (not a human) to describe what went wrong. There is a `[short list of standard fault codes](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/#_Toc478383510)`, so make your own if you need them. 
* faultstring - a human readable string describing what went wrong. E.g. _Database is unreachable._, _Validation failed._ or _Program error: Unhandled exception NullReferenceException._.
* detail - an optional element that contains application specific information about the error. E.g. validation errors or  a stacktrace of the exception that caused the error (not a good idea to send this information).

## Default exception processing.
If you throw an exception other than FaultException,
* faultcode will be a `soap:Client`.
* faultstring will be taken from (order of precedence) 
** a string returned by ExceptionTransformer function
** message of the inner exception
** message of the exception
* detail element won't be in the fault
* faultactor is empty 

How to customize faults (code).

# Extension points
A really cool graphic

This is mostly a reference documentation. See examples what you can do.
All extensibility points live in the `SoapCore.Extensibility` namespace.

# ISoapMessageFilter
A unified filter.

Determine: should context be really shared or not? Currently shared, because I can't ensure modification of context properties after use. Message is not immutable, so tough luck.

Exception handling: Filters shouldn't catch exceptions that bubble from downstream.
If something is wrong, change message, don't call next or throw exception.


## IAsyncMessageFilter
## IMessageFilter
## IMessageInspector
## IMessageInspector2
Replaced by `ISoapMessageFilter`.

## ExceptionTransformer
Can create a custom string for your fault if specified.
If not specified, use logic from FaultBodyWriter (i.e. take inner exception message, exception message ).

Wrapped by the `DefaultFaultExceptionTransformer`.
Added as DI through `AddSoapExceptionTransformer` where user supplies Func<Exception, string> and gets a strign. If not called, null and no custom stuff done in `IFaultExceptionTransformer`.

Issues
* Is not an interface
* overlapping with the IFaultExceptionTransformer, but just a little

## IFaultExceptionTransformer
 
## IModelBindingFilter
## IOperationInvoker

## ServiceActionFilter
actionFilter.OnSoapActionExecuting(
operation.Name,
arguments,
httpContext,
modelBindingOutput)

## ISoapModelBounder
I need to share state between points.
OnModelBound(operation.DispatchMethod, arguments)

## IOperationServiceTuner
operationTuner.Tune(httpContext,
serviceInstance,
operation)

https://github.com/DigDes/SoapCore/commit/3279f7e2173a51ddc7326503577c87db912d6fde
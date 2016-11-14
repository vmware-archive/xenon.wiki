# Overview
This page will talk in detail about external authentication support in xenon and how any xenon based application can be coded to authenticate against an external source.

# Prerequisites
It's recommended to go through these topics below if you have not already done, these will give you an understanding of  existing basic authentication and authorization in xenon

* [Authentication and Authorization Tutorial](./Authentication-And-Authorization-Tutorial)

* [Authentication and Authorization Design](./Authentication-and-Authorization-Design)

# External Authentication in xenon

Xenon has support for authenticating against a oauth based authorization server. When a xenon based application is coded to authenticate against an external authentication provider then all
un-authenticated requests for your xenon application will be redirected to the url of the configured authentication server. Upon redirection user will be asked to provide the username and password to login to the external source and only after a successful authentication he will be redirected back to the xenon based application.

Subsequent requests will go through as the above steps will set a access token from external authentication provider as a xenon auth cookie.

## Pre-requisites for external authentication

You will need to have the following pre-requisites for enabling external authentication in your
application.

1) Similar to enabling basic authentication, external authentication will come into play only when the authorization is enabled.

2) Register your application with a authorization server, this is needed for the authorization server to identify your application when you request for authentication. 

You can find more details about this over [here]( https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2)

3) You will need to write a AuthenticationService which will take care of retrieving a oauth accessToken from the authorization server post authenticatiion and also do verification of the token. There could be multiple implementations of the AuthenticationService depending on your authorization server.

_code: [SampleAuthenticationService.java](https://github.com/vmware/xenon/blob/master/xenon-samples/src/main/java/com/vmware/xenon/services/samples/SampleAuthenticationService.java)_

```java
/**
 * This service provides the sample implementation of an AuthenticationService which
 * can be used by the ServiceHost to support external authentication.
 *
 * Some of the important functionalities of this service are:
 * <ol>
 * <li> Redirect un-authenticated requests to an external authentication provider </li>
 * <li> Retrieve accessToken from external authentication provider - LOGIN </li>
 * <li> Validate an accessToken with external authentication provider - TOKEN VERIFICATION </li>
 * <li> Validate an accessToken with external authentication provider - LOGOUT </li>
 * </ol>
 * <br>
 * The role of this service is to let the developer of an AuthenticationService
 * know the contracts between the xenon framework his/her service.
 * So, most of the functionalities in this sample service are inline, however the actual service
 * implementations will need to talk to the external authentication provider
 */
public class SampleAuthenticationService extends StatelessService {

    public static final String SELF_LINK = UriUtils.buildUriPath(ServiceUriPaths.CORE_AUTHN,
            "sample");

    // this sample service will use the following hard coded string as access token
    public static final String ACCESS_TOKEN = "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9."
            + "eyJpc3MiOiJ4biIsInN1YiI6Ii9jb3JlL2F1dGh6L3Vz";

    /**
     * GET method needs to be implementing the LOGIN requests only, its useful to expose
     * LOGIN in GET to support redirection from external authentication providers after user
     * authenticates against them. Since we need to support external redirections we don't
     * rely on any pragma here.
     */
    @Override
    public void handleGet(Operation op) {
        // actual implementation will expect this to be called from an external
        // authentication provider and use any kind of code shared by it to
        // get an accessToken and then use the access token to create an authorization
        // context and use it.

        // just use the predefined ACCESS_TOKEN to create an authorization context
        // and set it.
        associateAuthorizationContext(this, op, ACCESS_TOKEN);
        op.complete();
    }

    /**
     * POST methods are meant for LOGIN, TOKEN VERIFICATION and LOGOUT based on the
     * pragma's PRAGMA_DIRECTIVE_AUTHENTICATE and Operation.PRAGMA_DIRECTIVE_VERIFY_TOKEN
     * in the header.
     */

    @Override
    public void handlePost(Operation op) {
        // actual implementation will retrieve access token, verify an existing token or
        // invalidate a token for logout based on the pragma header.

        // the sample service is just doing a token verification based on pragma header
        if (!op.hasPragmaDirective(Operation.PRAGMA_DIRECTIVE_VERIFY_TOKEN)) {
            op.fail(new IllegalStateException("Invalid request"));
            return;
        }
        op.removePragmaDirective(Operation.PRAGMA_DIRECTIVE_VERIFY_TOKEN);
        String token = BasicAuthenticationUtils.getAuthToken(op);
        if (token == null) {
            op.fail(new IllegalArgumentException("Token is empty"));
            return;
        }

        if (token.equals(ACCESS_TOKEN)) {
            // create and return a claims object for system user since our test uses system user
            Claims claims = getClaims();
            op.setBodyNoCloning(claims);
            op.complete();
            return;
        }
        op.fail(new IllegalArgumentException("Invalid Token!"));
    }

    private void associateAuthorizationContext(Service service, Operation op, String token) {
        // actual implementations will need to generate the Claims object
        // by decoding the access token provided from the external authentication provider

        // the sample service is using a locally created Claims object
        Claims claims = getClaims();

        AuthorizationContext.Builder ab = AuthorizationContext.Builder.create();
        ab.setClaims(claims);
        ab.setToken(token);

        // this is required for the NettyClientRequestHandler to propagate the
        // access token as headers to the clients.
        ab.setPropagateToClient(true);

        // associate resulting authorization context with operation.
        service.setAuthorizationContext(op, ab.getResult());
    }

    private Claims getClaims() {
        Claims.Builder builder = new Claims.Builder();
        builder.setIssuer(AuthenticationConstants.DEFAULT_ISSUER);

        // the claims object has to be associated with a valid userLink as subject,
        // in case of actual implementation this user if already does not exist
        // will have to be created.
        builder.setSubject(SystemUserService.SELF_LINK);
        return builder.getResult();
    }

    @Override
    public void authorizeRequest(Operation op) {
        op.complete();
    }

    /**
     * Override this method to specify an URL to redirect any un-authenticated requests.
     */
    @Override
    public boolean queueRequest(Operation op) {
        // its important to only redirect un-authenticated requests for this service
        if (op.getUri().getPath().equals(getSelfLink())) {
            return false;
        }

        // the sample says redirect to vmware.com, it should be the url of the external
        // authentication provider.

        // the code to remember the actual url requested before redirection can go in here
        // so that the authentication service respond with a redirect later after
        // getting the token.
        op.addResponseHeader(Operation.LOCATION_HEADER, "http://www.vmware.com");
        op.setStatusCode(Operation.STATUS_CODE_MOVED_TEMP);
        op.complete();
        return true;
    }
}
```

## Consuming an authentication service
This section talks about consuming an implementation of authentication service in your custom service host. 

The developer of the custom service host will need to set the authentication service on ServiceHost.java during initialization of the service host. You can find the sample code below
on how to do it.

```java
public class SampleHost extends ServiceHost {

    public static void main(String[] args) throws Throwable {
        SampleHost h = new SampleHost();
        h.initialize(args);

        // set the authentication service here
        // lets use the SampleAuthenticationService as an example
        h.setAuthenticationService(new SampleAuthenticationService());

        // your implementation of authentication service might take some arguments
        // in it's constructor specific to its external authetication provider

        // start the core and custom services
        // you don't have to start the authentication service explicitly 
        // the framework will take care of starting it
        h.start();

        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            h.log(Level.WARNING, "Host stopping ...");
            h.stop();
            h.log(Level.WARNING, "Host is stopped");
        }));
    }
}
``` 

## Co-existence of basic and external authentication 
Whether an external authentication service is provided or not, the basic authentication will be present. So all the previosly generated tokens from basic authentication will continue to work. You could also generate new access tokens on local user authentication.





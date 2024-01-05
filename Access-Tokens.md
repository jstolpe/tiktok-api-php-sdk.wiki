To get an access token, users must first login through the TikTok login dialog. TikTok will then send the user back to your redirect uri with a code variable in the url which you then exchange for an access token. We can also refresh or revoke an access token

## TikTok Login Kit Dialog
Display a link for the user to click on and login with TikTok. Once the user logs in with TikTok, TikTok will send them to the redirect uri. The redirect uri in your code must also be entered in the TikTok Login settings of you app under "Redirect URIs" section under "Login Kit".
```php
use TikTok\Authentication\Authentication;

$authentication = new Authentication( array( // instantiate authentication
    'client_key' => '<CLIENT_KEY>', // client key from your app
    'client_secret' => '<CLIENT_SECRET>' // client secret from your app
) );

// uri TikTok will send the user to after they login that must match what you have in your app dashboard
$redirectUri = 'https://path/to/tiktok/login/redirect.php';

$scopes = array( // a list of approved scopes by tiktok for your app
    'user.info.basic',
    'user.info.profile',
    'user.info.stats',
    'video.publish',
    'video.upload',
    'video.list'
);

// get TikTok login url
$authenticationUrl = $authentication->getAuthenticationUrl( $redirectUri, $scopes );

// display login dialog link
echo '<a href="' . $authenticationUrl . '">' .
    '<img src="/path/to/tiktok/logo.png" /> Continue With TikTok' .
'</a>';
```
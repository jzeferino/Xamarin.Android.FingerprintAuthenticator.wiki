# Xamarin.Android.Fingerprint

<table>
<tbody>
<tr>
<td><a href="#authenticationerrorcodes">AuthenticationErrorCodes</a></td>
<td><a href="#authenticationhelpcodes">AuthenticationHelpCodes</a></td>
</tr>
<tr>
<td><a href="#cryptoobjectbuilder">CryptoObjectBuilder</a></td>
<td><a href="#fingerprintauthenticator">FingerprintAuthenticator</a></td>
</tr>
<tr>
<td><a href="#ifingerprintauthenticatorcallbacks">IFingerprintAuthenticatorCallbacks</a></td>
</tr>
</tbody>
</table>


## AuthenticationErrorCodes

Authentication error codes.

### ErrorCanceled

The operation was canceled because the fingerprint sensor is unavailable. For example, this may happen when the user is switched, the device is locked or another pending operation prevents or disables it.

### ErrorHwUnavailable

The hardware is unavailable. Try again later.

### ErrorLockout

The operation was canceled because the API is locked out due to too many attempts.

### ErrorNoSpace

Error state returned for operations like enrollment; the operation cannot be completed because there's not enough storage remaining to complete the operation.

### ErrorTimeout

Error state returned when the current request has been running too long. This is intended to prevent programs from waiting for the fingerprint sensor indefinitely. The timeout is platform and sensor-specific, but is generally on the order of 30 seconds.

### ErrorUnableToProcess

Error state returned when the sensor was unable to process the current image.

### Unexpected

Unexpected error.


## AuthenticationHelpCodes

Authentication help codes.

### AcquiredGood

The image acquired was good.

### AcquiredImagerDirty

The fingerprint image was too noisy due to suspected or detected dirt on the sensor. For example, it's reasonable return this after multiple <a href="#authenticationhelpcodes.acquiredinsufficient">AuthenticationHelpCodes.AcquiredInsufficient</a> or actual detection of dirt on the sensor (stuck pixels, swaths, etc.). The user is expected to take action to clean the sensor when this is returned.

### AcquiredInsufficient

The fingerprint image was too noisy to process due to a detected condition (i.e. dry skin) or a possibly dirty sensor <a href="#authenticationhelpcodes.acquiredimagerdirty">AuthenticationHelpCodes.AcquiredImagerDirty</a>.

### AcquiredPartial

Only a partial fingerprint image was detected. During enrollment, the user should be informed on what needs to happen to resolve this problem, e.g. "press firmly on sensor."

### AcquiredTooFast

The fingerprint image was incomplete due to quick motion. While mostly appropriate for linear array sensors, this could also happen if the finger was moved during acquisition. The user should be asked to move the finger slower (linear) or leave the finger on the sensor longer.

### AcquiredTooSlow

The fingerprint image was unreadable due to lack of motion. This is most appropriate for linear array sensors that require a swipe motion.


## CryptoObjectBuilder

This class encapsulates the creation of a CryptoObject based on a javax.crypto.Cipher.

#### Remarks

Each invocation of BuildCryptoObject will instantiate a new CryptoObjet.

### CreateCipher(retry)

Creates the cipher.

#### Returns

The cipher.

| Name | Description |
| ---- | ----------- |
| retry | *System.Boolean*<br>If set to `true`, recreate the key and try again. |

### CreateKey

Creates the Key for fingerprint authentication.


## FingerprintAuthenticator

Fingerprint authenticator.

### Constructor(context, callbacks)

Initializes a new instance of the <a href="#fingerprintauthenticator">FingerprintAuthenticator</a> class.

| Name | Description |
| ---- | ----------- |
| context | *Android.Content.Context*<br>Context. |
| callbacks | *Xamarin.Android.Fingerprint.FingerprintAuthenticator.IFingerprintAuthenticatorCallbacks*<br>Callbacks. |


## IFingerprintAuthenticatorCallbacks

Fingerprint authenticator callbacks.

### AuthenticationError(errorCode, humanReadableMessage)

Called when an unrecoverable error has been encountered and the operation is complete. No further callbacks will be made on this object.

| Name | Description |
| ---- | ----------- |
| errorCode | *Xamarin.Android.Fingerprint.AuthenticationErrorCodes*<br>Error code. |
| humanReadableMessage | *System.String*<br>Human readable message. |

### AuthenticationHelp(helpCode, humanReadableMessage)

Called when a recoverable error has been encountered during authentication. The help string is provided to give the user guidance for what went wrong, such as "Sensor dirty, please clean it."

| Name | Description |
| ---- | ----------- |
| helpCode | *Xamarin.Android.Fingerprint.AuthenticationHelpCodes*<br>Help code. |
| humanReadableMessage | *System.String*<br>Human readable message. |

### AuthenticationSucceded

Called on authentication sucess.

### FingerprintNotRecognized

Called when a fingerprint is valid but not recognized.

### FingerprintNotSupported

Called when no fingerprint hardware available or unsuported OS.

### FingerprintsNotEnrolled

Callend when no fingerprints are registered in the system.

### Xamarin.Android.Fingerprint.FingerprintAuthenticator.InternalIsFingerprintAvailable

Check the fingerprint is available.

#### Returns

`true`, if fingerprint is available, `false` otherwise.

### Xamarin.Android.Fingerprint.FingerprintAuthenticator.IsFingerprintAvailable(context)

Check if fingerprint is available.

#### Returns

`true`, if fingerprint available, `false` otherwise.

| Name | Description |
| ---- | ----------- |
| context | *Android.Content.Context*<br>Context. |

### Xamarin.Android.Fingerprint.FingerprintAuthenticator.StartAuthentication

Starts the authentication.

### Xamarin.Android.Fingerprint.FingerprintAuthenticator.StopAuthentication

Stops the authentication.

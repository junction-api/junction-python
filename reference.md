# Reference
## Link
<details><summary><code>client.link.<a href="src/junction/link/client.py">list_bulk_ops</a>(...) -> BulkOpsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.list_bulk_ops(
    next_cursor="next_cursor",
    page_size=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">bulk_import</a>(...) -> BulkImportConnectionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, OAuthProviders, ConnectionRecipe
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.bulk_import(
    provider=OAuthProviders.OURA,
    connections=[
        ConnectionRecipe(
            user_id="user_id",
            access_token="access_token",
            refresh_token="refresh_token",
            provider_id="provider_id",
            expires_at=1,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**connections:** `typing.List[ConnectionRecipe]` 
    
</dd>
</dl>

<dl>
<dd>

**wait_for_completion:** `typing.Optional[bool]` 


Whether or not the endpoint should wait for the Bulk Op to complete before responding.

When `wait_for_completion` is enabled, the endpoint may respond 200 OK if the Bulk Op takes less than 20 seconds to complete.

Otherwise, the endpoint always responds with 202 Created once the submitted data have been enqueued successfully. You can use
the [List Bulk Ops](https://docs.junction.com/api-reference/link/list-bulk-ops) endpoint to inspect the progress of the Bulk Op.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">bulk_trigger_historical_pull</a>(...) -> typing.Any</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, OAuthProviders
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.bulk_trigger_historical_pull(
    user_ids=[
        "user_ids"
    ],
    provider=OAuthProviders.OURA,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_ids:** `typing.List[str]` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**wait_for_completion:** `typing.Optional[bool]` 


Whether or not the endpoint should wait for the Bulk Op to complete before responding.

When `wait_for_completion` is enabled, the endpoint may respond 200 OK if the Bulk Op takes less than 20 seconds to complete.

Otherwise, the endpoint always responds with 202 Created once the submitted data have been enqueued successfully. You can use
the [List Bulk Ops](https://docs.junction.com/api-reference/link/list-bulk-ops) endpoint to inspect the progress of the Bulk Op.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">bulk_export</a>(...) -> BulkExportConnectionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, OAuthProviders
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.bulk_export(
    provider=OAuthProviders.OURA,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**user_ids:** `typing.Optional[typing.List[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**next_token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">bulk_pause</a>(...) -> typing.Any</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, OAuthProviders
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.bulk_pause(
    user_ids=[
        "user_ids"
    ],
    provider=OAuthProviders.OURA,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_ids:** `typing.List[str]` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">token</a>(...) -> LinkTokenExchangeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Endpoint to generate a user link token, to be used throughout the Junction
link process. The Junction link token is a one time use token, that
expires after 10 minutes. If you would like Junction Link widget to launch
with a specific provider, pass in a provider in the body. If you would
like to redirect to a custom url after successful or error connection,
pass in your own custom redirect_url parameter.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.token(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` — User id returned by Junction create user request. This id should be stored in your database against the user and used for all interactions with the Junction API.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[Providers]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**redirect_url:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**filter_on_providers:** `typing.Optional[typing.List[Providers]]` 

An allowlist of providers dictating what Junction Link Widget should show to the end user.
If unspecified, all linkable providers are shown.

This has no effect on programmatic Junction Link API usage.
    
</dd>
</dl>

<dl>
<dd>

**on_error:** `typing.Optional[typing.Literal]` 

By default, Junction Link Widget input forms for password and email providers have in-built error handling.

Specifying `on_error=redirect` disables this Junction Link Widget UI behaviour — it would
instead redirect to your `redirect_url`, with Link Error parameters injected.

This has no effect on OAuth providers — they always redirect to your `redirect_url`. This also has
no effect on programmatic Junction Link API usage.
    
</dd>
</dl>

<dl>
<dd>

**on_close:** `typing.Optional[typing.Literal]` 

By default, Junction Link Widget closes the window or tab when the user taps the Close button.

Specifying `on_close=redirect` would change the Close button behaviour to redirect to your `redirect_url`
with the `user_cancelled` error specified.

This has no effect on programmatic Junction Link API usage.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">code_create</a>(...) -> VitalTokenCreatedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generate a token to invite a user of Junction mobile app to your team
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment
import datetime

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.code_create(
    user_id="user_id",
    expires_at=datetime.datetime.fromisoformat("2024-01-15T09:30:00+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**expires_at:** `typing.Optional[datetime.datetime]` — When the link code should expire. Defaults to server time plus 1 hour.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">generate_oauth_link</a>(...) -> Source</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint generates an OAuth link for oauth provider
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, OAuthProviders
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.generate_oauth_link(
    oauth_provider=OAuthProviders.OURA,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**oauth_provider:** `OAuthProviders` 
    
</dd>
</dl>

<dl>
<dd>

**vital_link_token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">connect_password_provider</a>(...) -> ProviderLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This connects auth providers that are password based.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, PasswordProviders
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.connect_password_provider(
    provider=PasswordProviders.WHOOP,
    username="username",
    password="password",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `PasswordProviders` 
    
</dd>
</dl>

<dl>
<dd>

**username:** `str` — Username for provider
    
</dd>
</dl>

<dl>
<dd>

**password:** `str` — Password for provider
    
</dd>
</dl>

<dl>
<dd>

**vital_link_token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[Region]` — Provider region to authenticate against. Only applicable to specific providers. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">complete_password_provider_mfa</a>(...) -> ProviderLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This connects auth providers that are password based.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, PasswordProviders
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.complete_password_provider_mfa(
    provider=PasswordProviders.WHOOP,
    mfa_code="mfa_code",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `PasswordProviders` 
    
</dd>
</dl>

<dl>
<dd>

**mfa_code:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**vital_link_token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">connect_email_auth_provider</a>(...) -> typing.Any</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This connects auth providers that are email based.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.connect_email_auth_provider(
    email="email",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `EmailProviders` 
    
</dd>
</dl>

<dl>
<dd>

**email:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**vital_link_token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**email_provider_auth_link_provider:** `typing.Optional[Providers]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[Region]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">get_all_providers</a>(...) -> typing.List[SourceLink]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET List of all available providers given the generated link token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.get_all_providers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vital_link_token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.link.<a href="src/junction/link/client.py">connect_demo_provider</a>(...) -> DemoConnectionStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST Connect the given Junction user to a demo provider.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, DemoProviders
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.link.connect_demo_provider(
    user_id="user_id",
    provider=DemoProviders.APPLE_HEALTH_KIT,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` — Junction user ID
    
</dd>
</dl>

<dl>
<dd>

**provider:** `DemoProviders` — Demo provider. For more information, please check out our docs (https://docs.junction.com/wearables/providers/test_data) ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Electrocardiogram
<details><summary><code>client.electrocardiogram.<a href="src/junction/electrocardiogram/client.py">get</a>(...) -> ClientFacingElectrocardiogramResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get electrocardiogram summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.electrocardiogram.get(
    user_id="user_id",
    start_date="start_date",
    end_date="end_date",
    provider="provider",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Start date in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — End date (inclusive) in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## SleepCycle
<details><summary><code>client.sleep_cycle.<a href="src/junction/sleep_cycle/client.py">get</a>(...) -> ClientSleepCycleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get sleep cycle for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.sleep_cycle.get(
    user_id="user_id",
    start_date="start_date",
    end_date="end_date",
    provider="provider",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Start date in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — End date (inclusive) in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Profile
<details><summary><code>client.profile.<a href="src/junction/profile/client.py">get</a>(...) -> ClientFacingProfile</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get profile for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.profile.get(
    user_id="user_id",
    provider="provider",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.profile.<a href="src/junction/profile/client.py">get_raw</a>(...) -> RawProfile</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw profile for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.profile.get_raw(
    user_id="user_id",
    provider="provider",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Devices
<details><summary><code>client.devices.<a href="src/junction/devices/client.py">get_raw</a>(...) -> RawDevicesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Devices for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.devices.get_raw(
    user_id="user_id",
    provider="provider",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Activity
<details><summary><code>client.activity.<a href="src/junction/activity/client.py">get</a>(...) -> ClientActivityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get activity summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.activity.get(
    user_id="user_id",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.activity.<a href="src/junction/activity/client.py">get_raw</a>(...) -> RawActivityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw activity summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.activity.get_raw(
    user_id="user_id",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Workouts
<details><summary><code>client.workouts.<a href="src/junction/workouts/client.py">get</a>(...) -> ClientWorkoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get workout summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.workouts.get(
    user_id="user_id",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.workouts.<a href="src/junction/workouts/client.py">get_raw</a>(...) -> RawWorkoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw workout summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.workouts.get_raw(
    user_id="user_id",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.workouts.<a href="src/junction/workouts/client.py">get_by_workout_id</a>(...) -> ClientFacingStream</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.workouts.get_by_workout_id(
    workout_id="workout_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workout_id:** `str` — The Junction ID for the workout
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sleep
<details><summary><code>client.sleep.<a href="src/junction/sleep/client.py">get</a>(...) -> ClientSleepResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get sleep summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.sleep.get(
    user_id="user_id",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sleep.<a href="src/junction/sleep/client.py">get_raw</a>(...) -> RawSleepResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw sleep summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.sleep.get_raw(
    user_id="user_id",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sleep.<a href="src/junction/sleep/client.py">get_stream_by_sleep_id</a>(...) -> ClientFacingSleepStream</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Sleep stream for a user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.sleep.get_stream_by_sleep_id(
    sleep_id="sleep_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sleep_id:** `str` — The Junction Sleep ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Body
<details><summary><code>client.body.<a href="src/junction/body/client.py">get</a>(...) -> ClientBodyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Body summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.body.get(
    user_id="user_id",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.body.<a href="src/junction/body/client.py">get_raw</a>(...) -> RawBodyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw Body summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.body.get_raw(
    user_id="user_id",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Meal
<details><summary><code>client.meal.<a href="src/junction/meal/client.py">get</a>(...) -> ClientFacingMealResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get user's meals
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.meal.get(
    user_id="user_id",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## MenstrualCycle
<details><summary><code>client.menstrual_cycle.<a href="src/junction/menstrual_cycle/client.py">get</a>(...) -> MenstrualCycleResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.menstrual_cycle.get(
    user_id="user_id",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Start date in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — End date (inclusive) in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Vitals
<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">workout_swimming_stroke_grouped</a>(...) -> GroupedWorkoutSwimmingStrokeResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.workout_swimming_stroke_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">workout_distance_grouped</a>(...) -> GroupedWorkoutDistanceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.workout_distance_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">heart_rate_recovery_one_minute_grouped</a>(...) -> GroupedHeartRateRecoveryOneMinuteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.heart_rate_recovery_one_minute_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">waist_circumference_grouped</a>(...) -> GroupedWaistCircumferenceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.waist_circumference_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">lean_body_mass_grouped</a>(...) -> GroupedLeanBodyMassResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.lean_body_mass_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">body_mass_index_grouped</a>(...) -> GroupedBodyMassIndexResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.body_mass_index_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">basal_body_temperature_grouped</a>(...) -> GroupedBasalBodyTemperatureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.basal_body_temperature_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">handwashing_grouped</a>(...) -> GroupedHandwashingResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.handwashing_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">daylight_exposure_grouped</a>(...) -> GroupedDaylightExposureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.daylight_exposure_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">uv_exposure_grouped</a>(...) -> GroupedUvExposureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.uv_exposure_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">fall_grouped</a>(...) -> GroupedFallResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.fall_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">inhaler_usage_grouped</a>(...) -> GroupedInhalerUsageResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.inhaler_usage_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">peak_expiratory_flow_rate_grouped</a>(...) -> GroupedPeakExpiratoryFlowRateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.peak_expiratory_flow_rate_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">forced_vital_capacity_grouped</a>(...) -> GroupedForcedVitalCapacityResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.forced_vital_capacity_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">forced_expiratory_volume1grouped</a>(...) -> GroupedForcedExpiratoryVolume1Response</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.forced_expiratory_volume1grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">wheelchair_push_grouped</a>(...) -> GroupedWheelchairPushResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.wheelchair_push_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">sleep_breathing_disturbance_grouped</a>(...) -> GroupedSleepBreathingDisturbanceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.sleep_breathing_disturbance_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">sleep_apnea_alert_grouped</a>(...) -> GroupedSleepApneaAlertResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.sleep_apnea_alert_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">stand_duration_grouped</a>(...) -> GroupedStandDurationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.stand_duration_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">stand_hour_grouped</a>(...) -> GroupedStandHourResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.stand_hour_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">heart_rate_alert_grouped</a>(...) -> GroupedHeartRateAlertResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.heart_rate_alert_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">afib_burden_grouped</a>(...) -> GroupedAFibBurdenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.afib_burden_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">workout_duration_grouped</a>(...) -> GroupedWorkoutDurationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.workout_duration_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">vo2max_grouped</a>(...) -> GroupedVo2MaxResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.vo2max_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">stress_level_grouped</a>(...) -> GroupedStressLevelResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.stress_level_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">mindfulness_minutes_grouped</a>(...) -> GroupedMindfulnessMinutesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.mindfulness_minutes_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">caffeine_grouped</a>(...) -> GroupedCaffeineResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.caffeine_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">water_grouped</a>(...) -> GroupedWaterResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.water_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">steps_grouped</a>(...) -> GroupedStepsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.steps_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">floors_climbed_grouped</a>(...) -> GroupedFloorsClimbedResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.floors_climbed_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">distance_grouped</a>(...) -> GroupedDistanceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.distance_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">calories_basal_grouped</a>(...) -> GroupedCaloriesBasalResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.calories_basal_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">calories_active_grouped</a>(...) -> GroupedCaloriesActiveResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.calories_active_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">respiratory_rate_grouped</a>(...) -> GroupedRespiratoryRateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.respiratory_rate_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">note_grouped</a>(...) -> GroupedNoteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.note_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">insulin_injection_grouped</a>(...) -> GroupedInsulinInjectionResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.insulin_injection_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">ige_grouped</a>(...) -> GroupedIgeResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.ige_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">igg_grouped</a>(...) -> GroupedIggResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.igg_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">hrv_grouped</a>(...) -> GroupedHrvResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.hrv_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">heartrate_grouped</a>(...) -> GroupedHeartRateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.heartrate_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">glucose_grouped</a>(...) -> GroupedGlucoseResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.glucose_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">cholesterol_grouped</a>(...) -> GroupedCholesterolResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.cholesterol_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">carbohydrates_grouped</a>(...) -> GroupedCarbohydratesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.carbohydrates_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">body_temperature_delta_grouped</a>(...) -> GroupedBodyTemperatureDeltaResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.body_temperature_delta_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">body_temperature_grouped</a>(...) -> GroupedBodyTemperatureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.body_temperature_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">body_weight_grouped</a>(...) -> GroupedBodyWeightResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.body_weight_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">body_fat_grouped</a>(...) -> GroupedBodyFatResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.body_fat_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">blood_oxygen_grouped</a>(...) -> GroupedBloodOxygenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.blood_oxygen_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">electrocardiogram_voltage_grouped</a>(...) -> GroupedElectrocardiogramVoltageResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.electrocardiogram_voltage_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vitals.<a href="src/junction/vitals/client.py">blood_pressure_grouped</a>(...) -> GroupedBloodPressureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.vitals.blood_pressure_grouped(
    user_id="user_id",
    cursor="cursor",
    next_cursor="next_cursor",
    provider="provider",
    start_date="start_date",
    end_date="end_date",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `str` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[str]` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[str]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## User
<details><summary><code>client.user.<a href="src/junction/user/client.py">get_all</a>(...) -> PaginatedUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET All users for team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.get_all(
    offset=1,
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**offset:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">create</a>(...) -> ClientFacingUser</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST Create a Junction user given a client_user_id and returns the user_id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.create(
    client_user_id="client_user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**client_user_id:** `str` — A unique ID representing the end user. Typically this will be a user ID from your application. Personally identifiable information, such as an email address or phone number, should not be used in the client_user_id.
    
</dd>
</dl>

<dl>
<dd>

**fallback_time_zone:** `typing.Optional[str]` 


    Fallback time zone of the user, in the form of a valid IANA tzdatabase identifier (e.g., `Europe/London` or `America/Los_Angeles`).
    Used when pulling data from sources that are completely time zone agnostic (e.g., all time is relative to UTC clock, without any time zone attributions on data points).
    
    
</dd>
</dl>

<dl>
<dd>

**fallback_birth_date:** `typing.Optional[str]` — Fallback date of birth of the user, in YYYY-mm-dd format. Used for calculating max heartrate for providers that don not provide users' age.
    
</dd>
</dl>

<dl>
<dd>

**ingestion_start:** `typing.Optional[str]` — Starting bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**ingestion_end:** `typing.Optional[str]` — Ending bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**preferred_language:** `typing.Optional[PreferredLanguage]` — Language the patient prefers to be contacted in and to see the patient portal in, as a BCP 47 tag. Junction adds it to the patient portal links it generates, except embedded launch links, where the embedding partner sets the language. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">get_team_metrics</a>() -> MetricsResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET metrics for team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.get_team_metrics()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">get_connected_providers</a>(...) -> typing.Dict[str, typing.List[ClientFacingProviderWithStatus]]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET Users connected providers
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.get_connected_providers(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">get_latest_user_info</a>(...) -> UserInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.get_latest_user_info(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">create_insurance</a>(...) -> ClientFacingInsurance</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, ResponsibleRelationship, VitalCoreSchemasDbSchemasLabTestInsurancePersonDetails, Gender, Address
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.create_insurance(
    user_id="user_id",
    payor_code="payor_code",
    member_id="member_id",
    relationship=ResponsibleRelationship.SELF,
    insured=VitalCoreSchemasDbSchemasLabTestInsurancePersonDetails(
        first_name="first_name",
        last_name="last_name",
        gender=Gender.FEMALE,
        address=Address(
            first_line="first_line",
            country="country",
            zip="zip",
            city="city",
            state="state",
        ),
        dob="dob",
        email="email",
        phone_number="phone_number",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**payor_code:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**member_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**relationship:** `ResponsibleRelationship` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**insured:** `VitalCoreSchemasDbSchemasLabTestInsurancePersonDetails` 
    
</dd>
</dl>

<dl>
<dd>

**group_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**guarantor:** `typing.Optional[GuarantorDetails]` 
    
</dd>
</dl>

<dl>
<dd>

**is_primary:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">get_latest_insurance</a>(...) -> ClientFacingInsurance</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.get_latest_insurance(
    user_id="user_id",
    is_primary=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**is_primary:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">upsert_user_info</a>(...) -> UserInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, UserAddress
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.upsert_user_info(
    user_id="user_id",
    first_name="first_name",
    last_name="last_name",
    email="email",
    phone_number="phone_number",
    gender="gender",
    dob="dob",
    address=UserAddress(
        first_line="first_line",
        country="country",
        zip="zip",
        city="city",
        state="state",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**first_name:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**last_name:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**email:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**phone_number:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**gender:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**dob:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**address:** `UserAddress` 
    
</dd>
</dl>

<dl>
<dd>

**medical_proxy:** `typing.Optional[GuarantorDetails]` 
    
</dd>
</dl>

<dl>
<dd>

**race:** `typing.Optional[Race]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**ethnicity:** `typing.Optional[Ethnicity]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**sexual_orientation:** `typing.Optional[SexualOrientation]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**gender_identity:** `typing.Optional[GenderIdentity]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">get_by_client_user_id</a>(...) -> ClientFacingUser</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET user_id from client_user_id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.get_by_client_user_id(
    client_user_id="client_user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**client_user_id:** `str` — A unique ID representing the end user. Typically this will be a user ID number from your application. Personally identifiable information, such as an email address or phone number, should not be used in the client_user_id.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">deregister_provider</a>(...) -> UserSuccessResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, Providers
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.deregister_provider(
    user_id="user_id",
    provider=Providers.OURA,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `Providers` — Provider slug. e.g., `oura`, `fitbit`, `garmin`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">get</a>(...) -> ClientFacingUser</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.get(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">delete</a>(...) -> UserSuccessResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.delete(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.patch(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**fallback_time_zone:** `typing.Optional[str]` 


    Fallback time zone of the user, in the form of a valid IANA tzdatabase identifier (e.g., `Europe/London` or `America/Los_Angeles`).
    Used when pulling data from sources that are completely time zone agnostic (e.g., all time is relative to UTC clock, without any time zone attributions on data points).
    
    
</dd>
</dl>

<dl>
<dd>

**fallback_birth_date:** `typing.Optional[str]` — Fallback date of birth of the user, in YYYY-mm-dd format. Used for calculating max heartrate for providers that don not provide users' age.
    
</dd>
</dl>

<dl>
<dd>

**ingestion_start:** `typing.Optional[str]` — Starting bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**ingestion_end:** `typing.Optional[str]` — Ending bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**client_user_id:** `typing.Optional[str]` — A unique ID representing the end user. Typically this will be a user ID from your application. Personally identifiable information, such as an email address or phone number, should not be used in the client_user_id.
    
</dd>
</dl>

<dl>
<dd>

**preferred_language:** `typing.Optional[PreferredLanguage]` — Language the patient prefers to be contacted in and to see the patient portal in, as a BCP 47 tag. Junction adds it to the patient portal links it generates, except embedded launch links, where the embedding partner sets the language. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">undo_delete</a>(...) -> UserSuccessResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.undo_delete(
    user_id="user_id",
    client_user_id="client_user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — User ID to undo deletion. Mutually exclusive with `client_user_id`.
    
</dd>
</dl>

<dl>
<dd>

**client_user_id:** `typing.Optional[str]` — Client User ID to undo deletion. Mutually exclusive with `user_id`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">refresh</a>(...) -> UserRefreshSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Trigger a manual refresh for a specific user
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.refresh(
    user_id="user_id",
    timeout=1.1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**timeout:** `typing.Optional[float]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">get_devices</a>(...) -> typing.List[ClientFacingDevice]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.get_devices(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">get_device</a>(...) -> ClientFacingDevice</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.get_device(
    user_id="user_id",
    device_id="device_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**device_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">get_user_sign_in_token</a>(...) -> UserSignInTokenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.get_user_sign_in_token(
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.user.<a href="src/junction/user/client.py">create_portal_url</a>(...) -> CreateUserPortalUrlResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment
from junction.user import CreateUserPortalUrlBodyContext

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.user.create_portal_url(
    user_id="user_id",
    context=CreateUserPortalUrlBodyContext.LAUNCH,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**context:** `CreateUserPortalUrlBodyContext` 

`launch`: Generates a short-lived (minutes) portal URL that is intended for launching a user from your
authenticated web context directly into the Junction User Portal. This URL is not suitable for asynchronous
communications due to its verbosity as well as short-lived nature.

`communications`: Generates a long-lived (weeks) but shortened portal URL that is suitable for Emails, SMS
messages and other communication channels. Users may be asked to verify their identity with Email and SMS
authentication, e.g., when they open a short link on a new device. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `typing.Optional[str]` — If specified, the generated URL will deeplink to the specified Order.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Team
<details><summary><code>client.team.<a href="src/junction/team/client.py">get</a>(...) -> ClientFacingTeam</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.team.get(
    team_id="team_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**team_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.<a href="src/junction/team/client.py">get_user_by_id</a>(...) -> typing.List[ClientFacingUser]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search team users by user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.team.get_user_by_id(
    query_id="query_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.<a href="src/junction/team/client.py">get_svix_url</a>() -> typing.Dict[str, typing.Any]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.team.get_svix_url()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.<a href="src/junction/team/client.py">get_source_priorities</a>(...) -> typing.List[typing.Dict[str, typing.Any]]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET source priorities.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, PriorityResource
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.team.get_source_priorities(
    data_type=PriorityResource.WORKOUTS,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**data_type:** `typing.Optional[PriorityResource]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.<a href="src/junction/team/client.py">update_source_priorities</a>() -> typing.List[typing.Dict[str, typing.Any]]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Patch source priorities.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.team.update_source_priorities()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.<a href="src/junction/team/client.py">get_physicians</a>(...) -> typing.List[ClientFacingPhysician]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.team.get_physicians(
    team_id="team_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**team_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Providers
<details><summary><code>client.providers.<a href="src/junction/providers/client.py">get_all</a>(...) -> typing.List[ClientFacingProviderDetailed]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Provider list
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.providers.get_all(
    source_type="source_type",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**source_type:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Introspect
<details><summary><code>client.introspect.<a href="src/junction/introspect/client.py">get_user_resources</a>(...) -> UserResourcesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, Providers
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.introspect.get_user_resources(
    user_id="user_id",
    provider=Providers.OURA,
    user_limit=1,
    cursor="cursor",
    next_cursor="next_cursor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Filter by user ID.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[Providers]` 
    
</dd>
</dl>

<dl>
<dd>

**user_limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.introspect.<a href="src/junction/introspect/client.py">get_user_historical_pulls</a>(...) -> UserHistoricalPullsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, Providers
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.introspect.get_user_historical_pulls(
    user_id="user_id",
    provider=Providers.OURA,
    user_limit=1,
    cursor="cursor",
    next_cursor="next_cursor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Filter by user ID.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[Providers]` 
    
</dd>
</dl>

<dl>
<dd>

**user_limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LabTests
<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get</a>(...) -> typing.List[ClientFacingLabTest]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET all the lab tests the team has access to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, LabTestGenerationMethodFilter, LabTestCollectionMethod, LabTestStatus
from junction.environment import JunctionEnvironment
from junction.lab_tests import GetLabTestsRequestOrderKey, GetLabTestsRequestOrderDirection

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get(
    generation_method=LabTestGenerationMethodFilter.AUTO,
    lab_slug="lab_slug",
    collection_method=LabTestCollectionMethod.TESTKIT,
    status=LabTestStatus.ACTIVE,
    marker_ids=[
        1
    ],
    provider_ids=[
        "provider_ids"
    ],
    name="name",
    order_key=GetLabTestsRequestOrderKey.PRICE,
    order_direction=GetLabTestsRequestOrderDirection.ASC,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**generation_method:** `typing.Optional[LabTestGenerationMethodFilter]` — Filter on whether auto-generated lab tests created by Junction, manually created lab tests, or all lab tests should be returned.
    
</dd>
</dl>

<dl>
<dd>

**lab_slug:** `typing.Optional[str]` — Filter by the slug of the lab for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**collection_method:** `typing.Optional[LabTestCollectionMethod]` — Filter by the collection method for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[LabTestStatus]` — Filter by the status of these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**marker_ids:** `typing.Optional[typing.Union[typing.Optional[int], typing.Sequence[typing.Optional[int]]]]` — Filter to only include lab tests containing these marker IDs.
    
</dd>
</dl>

<dl>
<dd>

**provider_ids:** `typing.Optional[typing.Union[typing.Optional[str], typing.Sequence[typing.Optional[str]]]]` — Filter to only include lab tests containing these provider IDs.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Filter by the name of the lab test (a case-insensitive substring search).
    
</dd>
</dl>

<dl>
<dd>

**order_key:** `typing.Optional[GetLabTestsRequestOrderKey]` 
    
</dd>
</dl>

<dl>
<dd>

**order_direction:** `typing.Optional[GetLabTestsRequestOrderDirection]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">create</a>(...) -> ClientFacingLabTest</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, LabTestCollectionMethod
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.create(
    name="name",
    method=LabTestCollectionMethod.TESTKIT,
    description="description",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**method:** `LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**description:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**marker_ids:** `typing.Optional[typing.List[int]]` 
    
</dd>
</dl>

<dl>
<dd>

**provider_ids:** `typing.Optional[typing.List[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**fasting:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**lab_slug:** `typing.Optional[Labs]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_by_id</a>(...) -> ClientFacingLabTest</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET all the lab tests the team has access to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_by_id(
    lab_test_id="lab_test_id",
    version=1,
    lab_account_id="lab_account_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_test_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**version:** `typing.Optional[int]` — Immutable marker-set version. Omit to read the latest version.
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">update_lab_test</a>(...) -> ClientFacingLabTest</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.update_lab_test(
    lab_test_id="lab_test_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_test_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**active:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**marker_ids:** `typing.Optional[typing.List[int]]` — Complete marker membership for the panel. A changed set creates the new default version used by all subsequent orders.
    
</dd>
</dl>

<dl>
<dd>

**provider_ids:** `typing.Optional[typing.List[str]]` — Complete provider-code membership for the panel. A changed set creates the new default version used by all subsequent orders.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_markers</a>(...) -> GetMarkersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List active and orderable markers for a given Lab. Note that reflex markers are not included.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_markers(
    lab_id=[
        1
    ],
    lab_slug="lab_slug",
    name="name",
    a_la_carte_enabled=True,
    include_pricing=True,
    pricing="platform",
    lab_account_id="lab_account_id",
    page=1,
    size=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_id:** `typing.Optional[typing.Union[typing.Optional[int], typing.Sequence[typing.Optional[int]]]]` — The identifier Junction assigned to a lab partner.
    
</dd>
</dl>

<dl>
<dd>

**lab_slug:** `typing.Optional[str]` — The slug of the lab for these markers. If both lab_id and lab_slug are provided, lab_slug will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name or test code of an individual biomarker or a panel.
    
</dd>
</dl>

<dl>
<dd>

**a_la_carte_enabled:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**include_pricing:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**pricing:** `typing.Optional[typing.Literal]` 
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_markers_for_order_set</a>(...) -> GetMarkersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_markers_for_order_set(
    page=1,
    size=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `OrderSetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_markers_for_lab_test</a>(...) -> GetMarkersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all markers for a given Lab Test, as well as any associated reflex markers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_markers_for_lab_test(
    lab_test_id="lab_test_id",
    version=1,
    lab_account_id="lab_account_id",
    page=1,
    size=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_test_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**version:** `typing.Optional[int]` — Immutable marker-set version. Omit to read the latest version.
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_markers_by_lab_and_provider_id</a>(...) -> ClientFacingMarker</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET a specific marker for the given lab and provider_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_markers_by_lab_and_provider_id(
    provider_id="provider_id",
    lab_id=1,
    lab_account_id="lab_account_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**lab_id:** `int` 
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_labs</a>() -> typing.List[ClientFacingLab]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET all the labs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_labs()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_version_history</a>(...) -> GetLabTestVersionHistoryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List immutable marker-set versions under the established lab-tests resource.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_version_history(
    lab_test_id="lab_test_id",
    next_cursor="next_cursor",
    size=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_test_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">list_promotions</a>(...) -> typing.List[LabTestPromotion]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.list_promotions(
    source_sandbox_lab_test_ids=[
        "source_sandbox_lab_test_ids"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**source_sandbox_lab_test_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">resolve_org_template_lab_test</a>(...) -> ResolveLabTestTemplateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.resolve_org_template_lab_test(
    template_id="template_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**template_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">estimate_order_set_pricing</a>(...) -> EstimateOrderSetPricingResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, OrderSetRequest, LabTestCollectionMethod
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.estimate_order_set_pricing(
    order_sets=[
        OrderSetRequest()
    ],
    modality=LabTestCollectionMethod.TESTKIT,
    us_state="us_state",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_sets:** `typing.List[OrderSetRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**modality:** `LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**us_state:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**billing:** `typing.Optional[Billing]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_paginated</a>(...) -> LabTestResourcesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET lab tests the team has access to as a paginated list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, LabTestGenerationMethodFilter, LabTestCollectionMethod, LabTestStatus
from junction.environment import JunctionEnvironment
from junction.lab_tests import GetPaginatedLabTestsRequestVisibility, GetPaginatedLabTestsRequestOrderKey, GetPaginatedLabTestsRequestOrderDirection

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_paginated(
    lab_test_limit=1,
    next_cursor="next_cursor",
    include_pricing=True,
    pricing="platform",
    lab_account_id="lab_account_id",
    visibility=GetPaginatedLabTestsRequestVisibility.TEAM,
    generation_method=LabTestGenerationMethodFilter.AUTO,
    lab_slug="lab_slug",
    collection_method=LabTestCollectionMethod.TESTKIT,
    status=LabTestStatus.ACTIVE,
    marker_ids=[
        1
    ],
    provider_ids=[
        "provider_ids"
    ],
    name="name",
    order_key=GetPaginatedLabTestsRequestOrderKey.PRICE,
    order_direction=GetPaginatedLabTestsRequestOrderDirection.ASC,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_test_limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**include_pricing:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**pricing:** `typing.Optional[typing.Literal]` 
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**visibility:** `typing.Optional[GetPaginatedLabTestsRequestVisibility]` 
    
</dd>
</dl>

<dl>
<dd>

**generation_method:** `typing.Optional[LabTestGenerationMethodFilter]` — Filter on whether auto-generated lab tests created by Junction, manually created lab tests, or all lab tests should be returned.
    
</dd>
</dl>

<dl>
<dd>

**lab_slug:** `typing.Optional[str]` — Filter by the slug of the lab for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**collection_method:** `typing.Optional[LabTestCollectionMethod]` — Filter by the collection method for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[LabTestStatus]` — Filter by the status of these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**marker_ids:** `typing.Optional[typing.Union[typing.Optional[int], typing.Sequence[typing.Optional[int]]]]` — Filter to only include lab tests containing these marker IDs.
    
</dd>
</dl>

<dl>
<dd>

**provider_ids:** `typing.Optional[typing.Union[typing.Optional[str], typing.Sequence[typing.Optional[str]]]]` — Filter to only include lab tests containing these provider IDs.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Filter by the name of the lab test (a case-insensitive substring search).
    
</dd>
</dl>

<dl>
<dd>

**order_key:** `typing.Optional[GetPaginatedLabTestsRequestOrderKey]` 
    
</dd>
</dl>

<dl>
<dd>

**order_direction:** `typing.Optional[GetPaginatedLabTestsRequestOrderDirection]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_lab_test_collection_instructions</a>(...) -> GetLabTestCollectionInstructionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the tube count for an at-home phlebotomy lab test.

Requires enable_approxdraw. Labcorp reuses a saved count or refreshes it with an eligible
account. Other labs may also generate and store a collection-instructions PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_lab_test_collection_instructions(
    lab_test_id="lab_test_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_test_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_lab_test_collection_instruction_pdf</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET collection instructions for a lab test. Deprecated: use `POST /v3/lab_test/{lab_test_id}/create_collection_instruction_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_lab_test_collection_instruction_pdf(
    lab_test_id="lab_test_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_test_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">create_lab_test_collection_instruction_url</a>(...) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for a lab test's collection instructions PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.create_lab_test_collection_instruction_url(
    lab_test_id="lab_test_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_test_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_promotion_source</a>(...) -> LabTestPromotionSource</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_promotion_source(
    lab_test_id="lab_test_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_test_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_orders</a>(...) -> GetOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET many orders with filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, OrderLowLevelStatus, LabTestCollectionMethod, Interpretation, OrderActivationType
from junction.environment import JunctionEnvironment
import datetime
from junction.lab_tests import GetOrdersLabTestsRequestOrderKey, GetOrdersLabTestsRequestOrderDirection

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_orders(
    search_input="search_input",
    start_date=datetime.datetime.fromisoformat("2024-01-15T09:30:00+00:00"),
    end_date=datetime.datetime.fromisoformat("2024-01-15T09:30:00+00:00"),
    updated_start_date=datetime.datetime.fromisoformat("2024-01-15T09:30:00+00:00"),
    updated_end_date=datetime.datetime.fromisoformat("2024-01-15T09:30:00+00:00"),
    status=[
        OrderLowLevelStatus.ORDERED
    ],
    order_key=GetOrdersLabTestsRequestOrderKey.CREATED_AT,
    order_direction=GetOrdersLabTestsRequestOrderDirection.ASC,
    order_type=[
        LabTestCollectionMethod.TESTKIT
    ],
    is_critical=True,
    interpretation=Interpretation.NORMAL,
    order_activation_types=[
        OrderActivationType.CURRENT
    ],
    user_id="user_id",
    patient_name="patient_name",
    shipping_recipient_name="shipping_recipient_name",
    order_ids=[
        "order_ids"
    ],
    lab_ids=[
        1
    ],
    lab_account_id="lab_account_id",
    lab_test_ids=[
        "lab_test_ids"
    ],
    order_transaction_id="order_transaction_id",
    page=1,
    size=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**search_input:** `typing.Optional[str]` — Search by order id, user id, patient name, shipping dob, or shipping recipient name.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[datetime.datetime]` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `typing.Optional[datetime.datetime]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**updated_start_date:** `typing.Optional[datetime.datetime]` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**updated_end_date:** `typing.Optional[datetime.datetime]` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[typing.Union[typing.Optional[OrderLowLevelStatus], typing.Sequence[typing.Optional[OrderLowLevelStatus]]]]` — Filter by low level status.
    
</dd>
</dl>

<dl>
<dd>

**order_key:** `typing.Optional[GetOrdersLabTestsRequestOrderKey]` — Order key to sort by.
    
</dd>
</dl>

<dl>
<dd>

**order_direction:** `typing.Optional[GetOrdersLabTestsRequestOrderDirection]` — Order direction to sort by.
    
</dd>
</dl>

<dl>
<dd>

**order_type:** `typing.Optional[typing.Union[typing.Optional[LabTestCollectionMethod], typing.Sequence[typing.Optional[LabTestCollectionMethod]]]]` — Filter by method used to perform the lab test.
    
</dd>
</dl>

<dl>
<dd>

**is_critical:** `typing.Optional[bool]` — Filter by critical order status.
    
</dd>
</dl>

<dl>
<dd>

**interpretation:** `typing.Optional[Interpretation]` — Filter by result interpretation of the lab test.
    
</dd>
</dl>

<dl>
<dd>

**order_activation_types:** `typing.Optional[typing.Union[typing.Optional[OrderActivationType], typing.Sequence[typing.Optional[OrderActivationType]]]]` — Filter by activation type.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Filter by user ID.
    
</dd>
</dl>

<dl>
<dd>

**patient_name:** `typing.Optional[str]` — Filter by patient name.
    
</dd>
</dl>

<dl>
<dd>

**shipping_recipient_name:** `typing.Optional[str]` — Filter by shipping recipient name.
    
</dd>
</dl>

<dl>
<dd>

**order_ids:** `typing.Optional[typing.Union[typing.Optional[str], typing.Sequence[typing.Optional[str]]]]` — Filter by order ids.
    
</dd>
</dl>

<dl>
<dd>

**lab_ids:** `typing.Optional[typing.Union[typing.Optional[int], typing.Sequence[typing.Optional[int]]]]` — Filter by lab partner IDs.
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` — Filter by lab account ID.
    
</dd>
</dl>

<dl>
<dd>

**lab_test_ids:** `typing.Optional[typing.Union[typing.Optional[str], typing.Sequence[typing.Optional[str]]]]` — Filter by lab test IDs.
    
</dd>
</dl>

<dl>
<dd>

**order_transaction_id:** `typing.Optional[str]` — Filter by order transaction ID
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_phlebotomy_appointment_availability</a>(...) -> AppointmentAvailabilitySlots</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return the available time slots to book an appointment with a phlebotomist
for the given address and order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_phlebotomy_appointment_availability(
    start_date="start_date",
    first_line="first_line",
    city="city",
    state="state",
    zip_code="zip_code",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UsAddress` — At-home phlebotomy appointment address.
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[str]` — Start date for appointment availability
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">book_phlebotomy_appointment</a>(...) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Book an at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.book_phlebotomy_appointment(
    order_id="order_id",
    booking_key="booking_key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppointmentBookingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">request_phlebotomy_appointment</a>(...) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Request an at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, UsAddress, AppointmentProvider
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.request_phlebotomy_appointment(
    order_id="order_id",
    address=UsAddress(
        first_line="first_line",
        city="city",
        state="state",
        zip_code="zip_code",
    ),
    provider=AppointmentProvider.GETLABS,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**address:** `UsAddress` — At-home phlebotomy appointment address.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `AppointmentProvider` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**appointment_notes:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">reschedule_phlebotomy_appointment</a>(...) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reschedule a previously booked at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.reschedule_phlebotomy_appointment(
    order_id="order_id",
    booking_key="booking_key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppointmentRescheduleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">cancel_phlebotomy_appointment</a>(...) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a previously booked at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.cancel_phlebotomy_appointment(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**cancellation_reason:** `typing.Optional[PhlebotomyAppointmentCancellationReasonCode]` — Why the appointment is being cancelled: a `code` from the order's cancellation reasons. Unrelated to the `cancellation_reason` of a cancelled appointment event, which has its own values. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**cancellation_reason_id:** `typing.Optional[str]` — Deprecated. Use `cancellation_reason` instead. Mutually exclusive with `cancellation_reason`.
    
</dd>
</dl>

<dl>
<dd>

**notes:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_phlebotomy_appointment_cancellation_reason</a>() -> typing.List[ClientFacingAppointmentCancellationReason]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the list of reasons for cancelling an at-home phlebotomy appointment booked with GetLabs.

Use the order's cancellation reasons instead, which are the ones its appointment accepts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_phlebotomy_appointment_cancellation_reason()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_phlebotomy_cancellation_reasons</a>(...) -> GetOrderPhlebotomyAppointmentCancellationReasonsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the reasons accepted when cancelling the order's at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_phlebotomy_cancellation_reasons(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_phlebotomy_appointment</a>(...) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the appointment associated with an order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_phlebotomy_appointment(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_area_info</a>(...) -> AreaInfo</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET information about an area with respect to lab-testing.

Information returned:
* Whether a given zip code is served by our Phlebotomy network.
* List of Lab locations in the area.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, AllowedRadius, ClientFacingLabs
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_area_info(
    zip_code="zip_code",
    radius=AllowedRadius.TEN,
    lab=ClientFacingLabs.QUEST,
    labs=[
        ClientFacingLabs.QUEST
    ],
    lab_account_id="lab_account_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**zip_code:** `str` — Zip code of the area to check
    
</dd>
</dl>

<dl>
<dd>

**radius:** `typing.Optional[AllowedRadius]` — Radius in which to search in miles
    
</dd>
</dl>

<dl>
<dd>

**lab:** `typing.Optional[ClientFacingLabs]` — Lab to check for PSCs
    
</dd>
</dl>

<dl>
<dd>

**labs:** `typing.Optional[typing.Union[typing.Optional[ClientFacingLabs], typing.Sequence[typing.Optional[ClientFacingLabs]]]]` — List of labs to check for PSCs
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` — Lab Account ID to use for availability checks
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_psc_info</a>(...) -> PscInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, AllowedRadius, LabLocationCapability
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_psc_info(
    zip_code="zip_code",
    lab_id=1,
    radius=AllowedRadius.TEN,
    capabilities=[
        LabLocationCapability.STAT
    ],
    lab_account_id="lab_account_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**zip_code:** `str` — Zip code of the area to check
    
</dd>
</dl>

<dl>
<dd>

**lab_id:** `int` — Lab ID to check for PSCs
    
</dd>
</dl>

<dl>
<dd>

**radius:** `typing.Optional[AllowedRadius]` — Radius in which to search in miles. Note that we limit to 30 PSCs.
    
</dd>
</dl>

<dl>
<dd>

**capabilities:** `typing.Optional[typing.Union[typing.Optional[LabLocationCapability], typing.Sequence[typing.Optional[LabLocationCapability]]]]` — Filter for only locations with certain capabilities
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` — Lab Account ID to use for availability checks
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_order_psc_info</a>(...) -> PscInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, AllowedRadius, LabLocationCapability
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_order_psc_info(
    order_id="order_id",
    radius=AllowedRadius.TEN,
    capabilities=[
        LabLocationCapability.STAT
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**radius:** `typing.Optional[AllowedRadius]` — Radius in which to search in miles
    
</dd>
</dl>

<dl>
<dd>

**capabilities:** `typing.Optional[typing.Union[typing.Optional[LabLocationCapability], typing.Sequence[typing.Optional[LabLocationCapability]]]]` — Filter for only locations with certain capabilities
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_result_pdf</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint returns the lab results for the order. Deprecated: use `POST /v3/order/{order_id}/create_result_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_result_pdf(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">create_result_url</a>(...) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the order's result PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.create_result_url(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_result_metadata</a>(...) -> LabResultsMetadata</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return metadata related to order results, such as lab metadata,
provider and sample dates.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_result_metadata(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_result_raw</a>(...) -> LabResultsRaw</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return both metadata and raw json test data
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_result_raw(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_clinical_report</a>(...) -> GetOrderClinicalReportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return the current released Labcorp clinical report, including preliminary reports.

The saved report preserves the lab's specimen, test, observation, and note
structure. Lab times retain their source precision and have no inferred timezone.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_clinical_report(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_labels_pdf</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint returns the printed labels for the order. Deprecated: use `POST /v3/order/{order_id}/create_labels_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment
import datetime

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_labels_pdf(
    order_id="order_id",
    collection_date=datetime.datetime.fromisoformat("2024-01-15T09:30:00+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**collection_date:** `datetime.datetime` — Collection date
    
</dd>
</dl>

<dl>
<dd>

**number_of_labels:** `typing.Optional[int]` — Number of labels to generate
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">create_order_labels_url</a>(...) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the order's printed labels PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment
import datetime

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.create_order_labels_url(
    order_id="order_id",
    number_of_labels=1,
    collection_date=datetime.datetime.fromisoformat("2024-01-15T09:30:00+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**collection_date:** `datetime.datetime` — Collection date
    
</dd>
</dl>

<dl>
<dd>

**number_of_labels:** `typing.Optional[int]` — Number of labels to generate
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_psc_appointment_availability</a>(...) -> AppointmentAvailabilitySlots</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, AppointmentPscLabs, AllowedRadius
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_psc_appointment_availability(
    lab=AppointmentPscLabs.QUEST,
    start_date="start_date",
    site_codes=[
        "site_codes"
    ],
    zip_code="zip_code",
    radius=AllowedRadius.TEN,
    allow_stale=True,
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab:** `AppointmentPscLabs` — Lab to check for availability
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `typing.Optional[str]` — Start date for appointment availability
    
</dd>
</dl>

<dl>
<dd>

**site_codes:** `typing.Optional[typing.Union[typing.Optional[str], typing.Sequence[typing.Optional[str]]]]` — List of site codes to fetch availability for
    
</dd>
</dl>

<dl>
<dd>

**zip_code:** `typing.Optional[str]` — Zip code of the area to check
    
</dd>
</dl>

<dl>
<dd>

**radius:** `typing.Optional[AllowedRadius]` — Radius in which to search in miles
    
</dd>
</dl>

<dl>
<dd>

**allow_stale:** `typing.Optional[bool]` — Defaults to cached availability when supported, otherwise live availability. Set to false to require fresh availability.
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `typing.Optional[str]` — Order the slots are for. Pass it for paid checkout orders or when searching to reschedule. A live appointment limits availability to its network; otherwise a paid checkout order's quote limits the eligible networks, since booking refuses sites outside them.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">book_psc_appointment</a>(...) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.book_psc_appointment(
    order_id="order_id",
    booking_key="booking_key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppointmentBookingRequest` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Idempotency key for booking a PSC appointment.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_error:** `typing.Optional[typing.Literal]` — If `no-cache`, applies idempotency only to successful outcomes.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">reschedule_psc_appointment</a>(...) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.reschedule_psc_appointment(
    order_id="order_id",
    booking_key="booking_key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppointmentRescheduleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">cancel_psc_appointment</a>(...) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.cancel_psc_appointment(
    order_id="order_id",
    cancellation_reason_id="cancellationReasonId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**cancellation_reason_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**note:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_psc_appointment_cancellation_reason</a>() -> typing.List[ClientFacingAppointmentCancellationReason]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_psc_appointment_cancellation_reason()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_psc_appointment</a>(...) -> ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the appointment associated with an order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_psc_appointment(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_order_tracking</a>(...) -> OrderTracking</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get current estimates and immutable ETA update history for an order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_order_tracking(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_order_communications</a>(...) -> GetOrderCommunicationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the email and SMS messages Junction sent for an order, newest first, with each message's latest delivery status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, OrderCommunicationType
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_order_communications(
    order_id="order_id",
    channel=OrderCommunicationType.SMS,
    limit=1,
    next_cursor="next_cursor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**channel:** `typing.Optional[OrderCommunicationType]` — Return only messages on this channel.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum number of messages to return.
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_order_collection_instruction_pdf</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET collection instructions for an order. Deprecated: use `POST /v3/order/{order_id}/create_collection_instruction_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_order_collection_instruction_pdf(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">create_order_collection_instruction_url</a>(...) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for an order's collection instructions PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.create_order_collection_instruction_url(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_order_requistion_pdf</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET requisition pdf for an order. Deprecated: use `POST /v3/order/{order_id}/create_requisition_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_order_requistion_pdf(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">create_order_requisition_url</a>(...) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for an order's requisition PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.create_order_requisition_url(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_order_abn_pdf</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET ABN pdf for an order. Deprecated: use `POST /v3/order/{order_id}/create_abn_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_order_abn_pdf(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">create_order_abn_url</a>(...) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for an order's ABN PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.create_order_abn_url(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_order</a>(...) -> ClientFacingOrder</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET individual order by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_order(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">update_order</a>(...) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a modifiable order's scheduled activation date.

The order must be in `ordered` or `awaiting_registration` status. Setting
`activate_by` to a future date reschedules dispatch; setting it to `null`
clears the schedule and enqueues immediate dispatch for `ordered` orders.

Returns 400 when:
- the order is not in a modifiable status,
- the order was created for immediate processing (cannot be scheduled
  after the fact),
- `activate_by` is in the past.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.update_order(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**activate_by:** `typing.Optional[str]` — The date on which the order should be activated (dispatched to the lab). Must be today or a future date. Set to `null` to clear an existing scheduled date and dispatch the order immediately. Note: an order originally created for immediate processing (no `activate_by` at creation time) cannot be rescheduled — only orders that were created with an `activate_by` can have it changed or cleared.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">create_order</a>(...) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, PatientDetailsWithValidation, Gender, PatientAddressWithValidation
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.create_order(
    user_id="user_id",
    patient_details=PatientDetailsWithValidation(
        first_name="first_name",
        last_name="last_name",
        dob="dob",
        gender=Gender.FEMALE,
        phone_number="phone_number",
        email="email",
    ),
    patient_address=PatientAddressWithValidation(
        first_line="first_line",
        city="city",
        state="state",
        zip="zip",
        country="country",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**patient_details:** `PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patient_address:** `PatientAddressWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_error:** `typing.Optional[typing.Literal]` 
    
</dd>
</dl>

<dl>
<dd>

**lab_test_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**order_set:** `typing.Optional[OrderSetRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**collection_method:** `typing.Optional[LabTestCollectionMethod]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**physician:** `typing.Optional[PhysicianCreateRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**health_insurance:** `typing.Optional[HealthInsuranceCreateRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**priority:** `typing.Optional[bool]` — Defines whether order is priority or not. For some labs, this refers to a STAT order.
    
</dd>
</dl>

<dl>
<dd>

**billing_type:** `typing.Optional[Billing]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**icd_codes:** `typing.Optional[typing.List[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**consents:** `typing.Optional[typing.List[Consent]]` 
    
</dd>
</dl>

<dl>
<dd>

**activate_by:** `typing.Optional[str]` — Schedule an Order to be processed in a future date.
    
</dd>
</dl>

<dl>
<dd>

**aoe_answers:** `typing.Optional[typing.List[AoEAnswer]]` 
    
</dd>
</dl>

<dl>
<dd>

**passthrough:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**clinical_notes:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**patient_communication_override:** `typing.Optional[PatientCommunicationOverride]` — Patient communication channels for this order, per category. Categories left out use the team setting. Can't be changed after creation.
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**creator_member_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">import_order</a>(...) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, Billing, OrderSetRequest, LabTestCollectionMethod, PatientDetailsWithValidation, Gender, PatientAddress
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.import_order(
    user_id="user_id",
    billing_type=Billing.CLIENT_BILL,
    order_set=OrderSetRequest(),
    collection_method=LabTestCollectionMethod.TESTKIT,
    patient_details=PatientDetailsWithValidation(
        first_name="first_name",
        last_name="last_name",
        dob="dob",
        gender=Gender.FEMALE,
        phone_number="phone_number",
        email="email",
    ),
    patient_address=PatientAddress(
        receiver_name="receiver_name",
        first_line="first_line",
        city="city",
        state="state",
        zip="zip",
        country="country",
    ),
    sample_id="sample_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**billing_type:** `Billing` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**order_set:** `OrderSetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**collection_method:** `LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**patient_details:** `PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patient_address:** `PatientAddress` 
    
</dd>
</dl>

<dl>
<dd>

**sample_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**physician:** `typing.Optional[PhysicianCreateRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**patient_communication_override:** `typing.Optional[PatientCommunicationOverride]` — Patient communication channels for this order, per category. Categories left out use the team setting. Can't be changed after creation.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">cancel_order</a>(...) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST cancel order
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.cancel_order(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">simulate_order_process</a>(...) -> typing.Any</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get available test kits.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, OrderStatus, SimulationFlags
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.simulate_order_process(
    order_id="order_id",
    final_status=OrderStatus.RECEIVED_WALK_IN_TEST_ORDERED,
    delay=1,
    request=SimulationFlags(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**final_status:** `typing.Optional[OrderStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**delay:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Optional[SimulationFlags]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">update_on_site_collection_order_draw_completed</a>(...) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

PATCH update on site collection order when draw is completed
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.update_on_site_collection_order_draw_completed(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">list_unmatched_result_physicians</a>(...) -> ListUnmatchedResultPhysiciansResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.list_unmatched_result_physicians(
    limit=1,
    next_cursor="next_cursor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">list_unmatched_result_test_cases</a>() -> ListUnmatchedResultTestCasesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.list_unmatched_result_test_cases()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">create_unmatched_result_test</a>(...) -> CreateUnmatchedResultTestResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, UnmatchedResultTestCase, UnmatchedResultTestOrderSource
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.create_unmatched_result_test(
    idempotency_key="X-Idempotency-Key",
    case=UnmatchedResultTestCase.MATCH_COMPLETED,
    order_source=UnmatchedResultTestOrderSource.MANAGED,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotency_key:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**case:** `UnmatchedResultTestCase` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**order_source:** `UnmatchedResultTestOrderSource` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**orders:** `typing.Optional[typing.Dict[str, typing.Optional[str]]]` 
    
</dd>
</dl>

<dl>
<dd>

**result_status:** `typing.Optional[ResultStatus]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**interpretation:** `typing.Optional[Interpretation]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**lab_test_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**wrong_lab_test_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_unmatched_result_test</a>(...) -> GetUnmatchedResultTestResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_unmatched_result_test(
    run_id="run_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**run_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">list_unmatched_results</a>(...) -> ListUnmatchedResultResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, MatchDecisionCode, MatchReviewStatusFilter
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.list_unmatched_results(
    limit=1,
    next_cursor="next_cursor",
    decision_code=MatchDecisionCode.MATCH_SAMPLE_ID,
    lab_slug="lab_slug",
    status=MatchReviewStatusFilter.PENDING_CUSTOMER_REVIEW,
    created_at_start="created_at_start",
    created_at_end="created_at_end",
    search_input="search_input",
    critical_only=True,
    physician_npi="physician_npi",
    physician_npis=[
        "physician_npis"
    ],
    exclude_physician_npis=[
        "exclude_physician_npis"
    ],
    lab_account_id="lab_account_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**decision_code:** `typing.Optional[MatchDecisionCode]` — Filter by match decision code.
    
</dd>
</dl>

<dl>
<dd>

**lab_slug:** `typing.Optional[str]` — Filter by lab slug (e.g. `labcorp`, `quest`).
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[MatchReviewStatusFilter]` — Filter by review status. `pending_customer_review` returns items awaiting your action; `pending_customer_review:in_progress` returns items your team is working on; `pending_ops_review` returns items you have escalated for review.
    
</dd>
</dl>

<dl>
<dd>

**created_at_start:** `typing.Optional[str]` — Filter by result receipt date on or after this date (UTC, inclusive, YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**created_at_end:** `typing.Optional[str]` — Filter by result receipt date on or before this date (UTC, inclusive, YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**search_input:** `typing.Optional[str]` — Search by patient first name, last name, or date of birth (e.g. `Alice`, `Smith`, or `1990-01-15`), or by the raw result ID, order ID, or Junction user ID.
    
</dd>
</dl>

<dl>
<dd>

**critical_only:** `typing.Optional[bool]` — Return only critical unmatched results.
    
</dd>
</dl>

<dl>
<dd>

**physician_npi:** `typing.Optional[str]` — Filter by the NPI of the ordering physician reported by the lab on the result.
    
</dd>
</dl>

<dl>
<dd>

**physician_npis:** `typing.Optional[typing.Union[typing.Optional[str], typing.Sequence[typing.Optional[str]]]]` — Filter by several lab-reported ordering physician NPIs; a result matches any of them. Repeat the parameter for each NPI.
    
</dd>
</dl>

<dl>
<dd>

**exclude_physician_npis:** `typing.Optional[typing.Union[typing.Optional[str], typing.Sequence[typing.Optional[str]]]]` — Exclude results whose lab-reported ordering physician NPI is listed. Repeat the parameter for each NPI. Results without a reported physician are kept.
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` — Filter by the lab account reported on the result.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">get_unmatched_result</a>(...) -> UnmatchedResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.get_unmatched_result(
    raw_result_id="raw_result_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**raw_result_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">accept_unmatched_result</a>(...) -> ClientFacingOrder</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.accept_unmatched_result(
    raw_result_id="raw_result_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**raw_result_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**note:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**use_result_demographics:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">resolve_unmatched_result</a>(...) -> UnmatchedResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, UnmatchedResultResolutionAction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.resolve_unmatched_result(
    raw_result_id="raw_result_id",
    action=UnmatchedResultResolutionAction.REJECT,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**raw_result_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**action:** `UnmatchedResultResolutionAction` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**note:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">list_unmatched_result_updates</a>(...) -> ListUnmatchedResultUpdatesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.list_unmatched_result_updates(
    raw_result_id="raw_result_id",
    limit=1,
    next_cursor="next_cursor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**raw_result_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">create_unmatched_result_update</a>(...) -> UnmatchedResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.create_unmatched_result_update(
    raw_result_id="raw_result_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**raw_result_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**note:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[UnmatchedResultUpdateStatus]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_tests.<a href="src/junction/lab_tests/client.py">validate_icd_codes</a>(...) -> ValidateIcdCodesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_tests.validate_icd_codes(
    codes=[
        "codes"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**codes:** `typing.List[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## TestkitFulfillment
<details><summary><code>client.testkit_fulfillment.<a href="src/junction/testkit_fulfillment/client.py">cancel</a>(...) -> ClientFacingTestkitFulfillment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.testkit_fulfillment.cancel(
    testkit_fulfillment_id="testkit_fulfillment_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**testkit_fulfillment_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testkit_fulfillment.<a href="src/junction/testkit_fulfillment/client.py">get_many</a>(...) -> ListTestkitFulfillmentsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.testkit_fulfillment.get_many(
    next_cursor="next_cursor",
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testkit_fulfillment.<a href="src/junction/testkit_fulfillment/client.py">create</a>(...) -> CreateTestkitFulfillmentResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, CreateTestkitFulfillmentShippingDetails, CreateTestkitFulfillmentItemBody
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.testkit_fulfillment.create(
    shipping_details=CreateTestkitFulfillmentShippingDetails(
        receiver_name="receiver_name",
        first_line="first_line",
        city="city",
        state="state",
        zip="zip",
        country="country",
        phone_number="phone_number",
    ),
    items=[
        CreateTestkitFulfillmentItemBody(
            lab_test_id="lab_test_id",
            quantity=1,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**shipping_details:** `CreateTestkitFulfillmentShippingDetails` 
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.List[CreateTestkitFulfillmentItemBody]` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_error:** `typing.Optional[typing.Literal]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testkit_fulfillment.<a href="src/junction/testkit_fulfillment/client.py">get_orders</a>(...) -> ListTestkitFulfillmentOrdersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.testkit_fulfillment.get_orders(
    testkit_fulfillment_id="testkit_fulfillment_id",
    next_cursor="next_cursor",
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**testkit_fulfillment_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testkit_fulfillment.<a href="src/junction/testkit_fulfillment/client.py">get</a>(...) -> ClientFacingTestkitFulfillment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.testkit_fulfillment.get(
    testkit_fulfillment_id="testkit_fulfillment_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**testkit_fulfillment_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Compendium
<details><summary><code>client.compendium.<a href="src/junction/compendium/client.py">search</a>(...) -> SearchCompendiumResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, SearchMode
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.compendium.search(
    mode=SearchMode.CANONICAL,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**mode:** `SearchMode` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**query:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**cpt_codes:** `typing.Optional[typing.List[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**loinc_set_hash:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**labs:** `typing.Optional[typing.List[CompendiumSearchLabs]]` 
    
</dd>
</dl>

<dl>
<dd>

**include_related:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compendium.<a href="src/junction/compendium/client.py">convert</a>(...) -> ConvertCompendiumResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, CompendiumSearchLabs
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.compendium.convert(
    target_lab=CompendiumSearchLabs.LABCORP,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**target_lab:** `CompendiumSearchLabs` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**lab_test_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**provider_ids:** `typing.Optional[typing.List[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compendium.<a href="src/junction/compendium/client.py">search_orderable_tests</a>(...) -> SearchOrderableTestsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, CompendiumSearchLabs
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.compendium.search_orderable_tests(
    provider_ids=[
        "provider_ids"
    ],
    target_lab=CompendiumSearchLabs.LABCORP,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider_ids:** `typing.List[str]` 
    
</dd>
</dl>

<dl>
<dd>

**target_lab:** `CompendiumSearchLabs` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**per_provider_limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LabAccount
<details><summary><code>client.lab_account.<a href="src/junction/lab_account/client.py">get_team_lab_accounts</a>(...) -> GetTeamLabAccountsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, LabAccountStatus, Labs
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_account.get_team_lab_accounts(
    lab_account_id="lab_account_id",
    status=LabAccountStatus.ACTIVE,
    lab_slug=Labs.AYUMETRIX,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[LabAccountStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**lab_slug:** `typing.Optional[Labs]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## OrderTransaction
<details><summary><code>client.order_transaction.<a href="src/junction/order_transaction/client.py">get_transaction</a>(...) -> GetOrderTransactionResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.order_transaction.get_transaction(
    transaction_id="transaction_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transaction_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.order_transaction.<a href="src/junction/order_transaction/client.py">get_transaction_result</a>(...) -> LabResultsRaw</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.order_transaction.get_transaction_result(
    transaction_id="transaction_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transaction_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.order_transaction.<a href="src/junction/order_transaction/client.py">get_transaction_result_pdf</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated: use `POST /v3/order_transaction/{transaction_id}/create_result_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.order_transaction.get_transaction_result_pdf(
    transaction_id="transaction_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transaction_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.order_transaction.<a href="src/junction/order_transaction/client.py">create_transaction_result_url</a>(...) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the transaction's merged result PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.order_transaction.create_transaction_result_url(
    transaction_id="transaction_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transaction_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Testkit
<details><summary><code>client.testkit.<a href="src/junction/testkit/client.py">register</a>(...) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, PatientDetailsWithValidation, Gender, PatientAddressWithValidation
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.testkit.register(
    sample_id="sample_id",
    patient_details=PatientDetailsWithValidation(
        first_name="first_name",
        last_name="last_name",
        dob="dob",
        gender=Gender.FEMALE,
        phone_number="phone_number",
        email="email",
    ),
    patient_address=PatientAddressWithValidation(
        first_line="first_line",
        city="city",
        state="state",
        zip="zip",
        country="country",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sample_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**patient_details:** `PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patient_address:** `PatientAddressWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — The user ID of the patient. If it differs from the user currently associated with the unregistered testkit order, the order is rebound to this user at registration time. The user must exist on the same team as the order. If omitted, the order's existing user is kept.
    
</dd>
</dl>

<dl>
<dd>

**physician:** `typing.Optional[PhysicianCreateRequestBase]` 
    
</dd>
</dl>

<dl>
<dd>

**health_insurance:** `typing.Optional[HealthInsuranceCreateRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**consents:** `typing.Optional[typing.List[Consent]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testkit.<a href="src/junction/testkit/client.py">create_order</a>(...) -> PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an order for an unregistered testkit
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, ShippingAddressWithValidation
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.testkit.create_order(
    user_id="user_id",
    lab_test_id="lab_test_id",
    shipping_details=ShippingAddressWithValidation(
        receiver_name="receiver_name",
        first_line="first_line",
        city="city",
        state="state",
        zip="zip",
        country="country",
        phone_number="phone_number",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**lab_test_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**shipping_details:** `ShippingAddressWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_error:** `typing.Optional[typing.Literal]` 
    
</dd>
</dl>

<dl>
<dd>

**passthrough:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**patient_communication_override:** `typing.Optional[PatientCommunicationOverride]` — Patient communication channels for this order, per category. Categories left out use the team setting. Can't be changed after creation.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Order
<details><summary><code>client.order.<a href="src/junction/order/client.py">resend_events</a>(...) -> ResendWebhookResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replay a webhook for a given set of orders
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.order.resend_events()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_ids:** `typing.Optional[typing.List[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**start_at:** `typing.Optional[datetime.datetime]` 
    
</dd>
</dl>

<dl>
<dd>

**end_at:** `typing.Optional[datetime.datetime]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Insurance
<details><summary><code>client.insurance.<a href="src/junction/insurance/client.py">search_get_payor_info</a>(...) -> typing.List[ClientFacingPayorSearchResponse]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, PayorCodeExternalProvider
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.insurance.search_get_payor_info(
    insurance_name="insurance_name",
    provider=PayorCodeExternalProvider.CHANGE_HEALTHCARE,
    provider_payor_id="provider_payor_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**insurance_name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[PayorCodeExternalProvider]` 
    
</dd>
</dl>

<dl>
<dd>

**provider_payor_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.insurance.<a href="src/junction/insurance/client.py">search_payor_info</a>(...) -> typing.List[ClientFacingPayorSearchResponseDeprecated]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.insurance.search_payor_info()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**insurance_name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[PayorCodeExternalProvider]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**provider_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.insurance.<a href="src/junction/insurance/client.py">search_diagnosis</a>(...) -> typing.List[ClientFacingDiagnosisInformation]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.insurance.search_diagnosis(
    diagnosis_query="diagnosis_query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**diagnosis_query:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Payor
<details><summary><code>client.payor.<a href="src/junction/payor/client.py">create_payor</a>(...) -> ClientFacingPayor</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, Address
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.payor.create_payor(
    name="name",
    address=Address(
        first_line="first_line",
        country="country",
        zip="zip",
        city="city",
        state="state",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**address:** `Address` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `typing.Optional[PayorCodeExternalProvider]` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**provider_payor_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LabReport
<details><summary><code>client.lab_report.<a href="src/junction/lab_report/client.py">parser_create_job</a>(...) -> ParsingJob</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a parse job, uploads the file(s) to provider, persists the job row,
and starts the ParseLabReport. Returns a generated job_id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_report.parser_create_job(
    file=["example_file"],
    user_id="user_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file:** `typing.List[core.File]` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**needs_human_review:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.lab_report.<a href="src/junction/lab_report/client.py">parser_get_job</a>(...) -> ParsingJob</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the parse job status and stored result if completed.

Returns:
    ParseLabResultJobResponse with job status and parsed data (if complete)
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.lab_report.parser_get_job(
    job_id="job_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Checkout
<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">create_checkout_session</a>(...) -> CheckoutSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a checkout session for a quote.

Retries carrying the same X-Idempotency-Key attach to the existing session
and return its identifiers; omitting the key deliberately creates a fresh
attempt. The session expires at the quote's expiry or 24 hours after
creation, whichever comes first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, CheckoutSessionPayment, CheckoutSessionPaymentFlow, PatientDetailsWithValidation, Gender, PatientAddressWithValidation
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.create_checkout_session(
    quote_id="quote_id",
    user_id="user_id",
    payment=CheckoutSessionPayment(
        channel="stripe",
        flow=CheckoutSessionPaymentFlow.HOSTED_CHECKOUT,
    ),
    patient_details=PatientDetailsWithValidation(
        first_name="first_name",
        last_name="last_name",
        dob="dob",
        gender=Gender.FEMALE,
        phone_number="phone_number",
        email="email",
    ),
    patient_address=PatientAddressWithValidation(
        first_line="first_line",
        city="city",
        state="state",
        zip="zip",
        country="country",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quote_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**payment:** `CheckoutSessionPayment` 
    
</dd>
</dl>

<dl>
<dd>

**patient_details:** `PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patient_address:** `PatientAddressWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**appointment:** `typing.Optional[CheckoutSessionAppointment]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">get_checkout_session</a>(...) -> CheckoutSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the checkout session snapshot.

In-flight sessions reflect live workflow state; terminal sessions are
served from the persisted snapshot. A read arriving moments after session
creation can 404 until the workflow's first persistence write commits.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.get_checkout_session(
    checkout_session_id="checkout_session_id",
    include_payment=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**checkout_session_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**include_payment:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">create_checkout_session_receipt_url</a>(...) -> CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the checkout session's receipt PDF.

The receipt is available once the card payment is captured. Until then the card is only authorized and this
returns 404. It shows the tests ordered and the lab performing them, then the quote's lines, with those paid directly
to the lab grouped under its name, with their subtotal when there is more than one. Then the subtotal, sales tax,
the total and who to contact with questions. A receipt keeps the layout it was first created with, so older receipts
can differ.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.create_checkout_session_receipt_url(
    checkout_session_id="checkout_session_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**checkout_session_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">confirm_checkout_session</a>(...) -> CheckoutSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Confirm the checkout session after completing payment.

In-flight sessions verify payment against the channel (Stripe) and report
order progress; terminal sessions return the persisted snapshot untouched.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.confirm_checkout_session(
    checkout_session_id="checkout_session_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**checkout_session_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">list_addenda</a>(...) -> ListCheckoutAddendaResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.list_addenda(
    next_cursor="next_cursor",
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">create_addendum</a>(...) -> CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, CheckoutAddendumLineItem, CheckoutAddendumLineItemPublicLineItemCode, CheckoutAddendumCalculationType, TaxLineCategory
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.create_addendum(
    description="description",
    line_items=[
        CheckoutAddendumLineItem(
            public_line_item_code=CheckoutAddendumLineItemPublicLineItemCode.ORDER,
            code="code",
            description="description",
            calculation_type=CheckoutAddendumCalculationType.FIXED,
            tax_category=TaxLineCategory.LAB,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**description:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Literal` 
    
</dd>
</dl>

<dl>
<dd>

**line_items:** `typing.List[CheckoutAddendumLineItem]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">get_addendum</a>(...) -> CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.get_addendum(
    addendum_id="addendum_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendum_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">update_addendum</a>(...) -> CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.update_addendum(
    addendum_id="addendum_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendum_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[typing.Literal]` 
    
</dd>
</dl>

<dl>
<dd>

**line_items:** `typing.Optional[typing.List[CheckoutAddendumLineItem]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">submit_addendum</a>(...) -> CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.submit_addendum(
    addendum_id="addendum_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendum_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">archive_addendum</a>(...) -> CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.archive_addendum(
    addendum_id="addendum_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendum_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">create_quote</a>(...) -> CheckoutQuote</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, LabTestCollectionMethod
from junction.environment import JunctionEnvironment
from junction.checkout import CreateCheckoutQuoteBodyOrderSet_SingleLabTest

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.create_quote(
    order_set=CreateCheckoutQuoteBodyOrderSet_SingleLabTest(
        lab_test_id="lab_test_id",
    ),
    modality=LabTestCollectionMethod.TESTKIT,
    priority=True,
    us_state="us_state",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_set:** `CreateCheckoutQuoteBodyOrderSet` 
    
</dd>
</dl>

<dl>
<dd>

**modality:** `LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**priority:** `bool` 
    
</dd>
</dl>

<dl>
<dd>

**us_state:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**lab_account_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**checkout_addendum_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**walk_in_collection_networks:** `typing.Optional[typing.List[WalkInCollectionNetworkSlug]]` — The collection network whose PSC the patient will visit, at most one. Required when the lab fee is paid to the lab or the customer, as for Labcorp orders in NY, NJ and RI and for orders on the customer's own lab account elsewhere, since the PSC then decides who is paid the draw fee. Without one, the draw is priced at the highest draw fee across the networks the team can book for the lab and state.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">refine_quote</a>(...) -> CheckoutQuote</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.refine_quote(
    quote_id="quote_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quote_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**priority:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**walk_in_collection_networks:** `typing.Optional[typing.List[WalkInCollectionNetworkSlug]]` — Replaces the quote's collection network, at most one, and prices the draw again. A network can't be removed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.checkout.<a href="src/junction/checkout/client.py">get_quote</a>(...) -> CheckoutQuote</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.checkout.get_quote(
    quote_id="quote_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quote_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Aggregate
<details><summary><code>client.aggregate.<a href="src/junction/aggregate/client.py">query_one</a>(...) -> AggregationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction, RelativeTimeframe, Period, PeriodUnit, Query, AggregateExpr, SleepColumnExpr, SleepColumnExprSleep, AggregateExprFunc
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.aggregate.query_one(
    user_id="user_id",
    timeframe=RelativeTimeframe(
        type="relative",
        anchor="anchor",
        past=Period(
            unit=PeriodUnit.MINUTE,
        ),
    ),
    queries=[
        Query(
            select=[
                AggregateExpr(
                    arg=SleepColumnExpr(
                        sleep=SleepColumnExprSleep.ID,
                    ),
                    func=AggregateExprFunc.MEAN,
                )
            ],
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**accept:** `typing.Literal` 
    
</dd>
</dl>

<dl>
<dd>

**timeframe:** `QueryBatchTimeframe` 
    
</dd>
</dl>

<dl>
<dd>

**queries:** `typing.List[Query]` 
    
</dd>
</dl>

<dl>
<dd>

**config:** `typing.Optional[QueryConfig]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.aggregate.<a href="src/junction/aggregate/client.py">get_result_table_for_continuous_query</a>(...) -> AggregationResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.aggregate.get_result_table_for_continuous_query(
    user_id="user_id",
    query_id_or_slug="query_id_or_slug",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**query_id_or_slug:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**accept:** `typing.Literal` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.aggregate.<a href="src/junction/aggregate/client.py">get_task_history_for_continuous_query</a>(...) -> ContinuousQueryTaskHistoryResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from junction import Junction
from junction.environment import JunctionEnvironment

client = Junction(
    api_key="<value>",
    environment=JunctionEnvironment.PRODUCTION,
)

client.aggregate.get_task_history_for_continuous_query(
    user_id="user_id",
    query_id_or_slug="query_id_or_slug",
    next_cursor="next_cursor",
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**query_id_or_slug:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**next_cursor:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>


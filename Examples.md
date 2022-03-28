# Examples

## Google 2-legged JWT

See: [`spec/examples/google_spec.rb`](https://github.com/oauth-xx/oauth2/blob/master/spec/examples/google_spec.rb)

## omniauth-facebook

Use with `omniauth-facebook` gem: https://github.com/simi/omniauth-facebook

Use with v2+ of this gem.

```ruby
OAuth2::Response.register_parser(:facebook, []) do |body, response|
  if response.headers["content-type"].to_s.include?("application/json")
    OAuth2::Response::PARSERS[:json].call(body)
  else
    OAuth2::Response::PARSERS[:query].call(body)
  end
end

OmniAuth::Strategies::Facebook.configure do |config|
  config.token_params.merge!({ parse: :facebook })
end
```
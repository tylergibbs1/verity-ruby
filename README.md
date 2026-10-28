# Backwork Ruby SDK

[![CI](https://github.com/tylergibbs1/backwork-ruby/actions/workflows/ci.yml/badge.svg)](https://github.com/tylergibbs1/backwork-ruby/actions/workflows/ci.yml)

Official Ruby client for the [Backwork API](https://backworkhealth.com): Medicare coverage policies, medical code intelligence, prior authorization checks, claim validation, compliance review, and drug formulary evidence.

## Installation

Add it to your `Gemfile` from GitHub:

```ruby
gem 'backwork-sdk', git: 'https://github.com/tylergibbs1/backwork-ruby.git'
```

Or build this repository from source:

```bash
git clone https://github.com/tylergibbs1/backwork-ruby.git
cd backwork-ruby
gem build backwork-sdk.gemspec
gem install ./backwork-sdk-*.gem
```

Requires Ruby 2.7 or newer. The gem is named `backwork-sdk`; it is not on RubyGems yet, so `gem install backwork-sdk` will not find it until a release is published (see [Release](#release)).

## Quick start

```ruby
require 'backwork'

client = Backwork::Client.new(api_key: 'bwk_live_YOUR_API_KEY')

code = client.codes.lookup('76942', include: ['rvu', 'policies'])
puts code['data']['description']

prior_auth = client.prior_auth.check(
  procedure_codes: ['76942'],
  diagnosis_codes: ['M54.5'],
  state: 'TX',
  payer: 'medicare'
)

puts prior_auth['data']['pa_required']
```

Get an API key from the [Backwork dashboard](https://backworkhealth.com/dashboard).

## Resources

Each API area is a resource on the client:

| Resource | Methods |
| --- | --- |
| `client.codes` | `lookup`, `batch` |
| `client.policies` | `list`, `get`, `compare`, `changes` |
| `client.coverage` | `search_criteria`, `jurisdictions`, `evaluate` |
| `client.prior_auth` | `check`, `research`, `get_research` |
| `client.claims` | `validate`, `validate_legacy` |
| `client.compliance` | `unreviewed`, `acknowledge`, `bulk_acknowledge`, `stats` |
| `client.spending` | `by_code` |
| `client.drugs` | `formulary` |
| `client.webhooks` | `list`, `create(url:, events:)`, `update`, `delete`, `test` |
| `client.health` | API health check |

## Core workflows

### Code lookup

```ruby
result = client.codes.lookup(
  '76942',
  include: ['rvu', 'policies'],
  jurisdiction: 'JM',
  fuzzy: true
)
```

### Policy search and retrieval

```ruby
policies = client.policies.list(
  q: 'ultrasound guidance',
  mode: 'keyword',
  policy_type: 'LCD',
  jurisdiction: 'JM',
  status: 'active',
  limit: 25
)

policy = client.policies.get('L33831', include: ['criteria', 'codes'])
```

### Prior authorization and claim validation

```ruby
prior_auth = client.prior_auth.check(
  procedure_codes: ['76942'],
  diagnosis_codes: ['M54.5'],
  state: 'TX',
  payer: 'medicare'
)

claim = client.claims.validate(
  procedure_codes: ['99213'],
  diagnosis_codes: ['E11.9'],
  payer: 'Medicare',
  state: 'TX',
  date_of_service: '2026-05-23'
)

puts "#{claim['data']['coverage_status']} #{claim['data']['denial_risk']}"
puts claim['data']['issues']
```

### Coverage, spending, and compliance

```ruby
criteria = client.coverage.search_criteria(
  'diabetes',
  section: 'indications',
  limit: 10
)
puts "#{criteria['data'][0]['policy_id']}: #{criteria['data'][0]['policy_title']}"

spending = client.spending.by_code(codes: ['T1019', 'T1020'], year: 2023)
changes = client.compliance.unreviewed(limit: 10)
stats = client.compliance.stats
```

### Drug formulary evidence

```ruby
formulary = client.drugs.formulary('ozempic', payer: 'all', limit: 5)
```

## Error handling

```ruby
begin
  result = client.codes.lookup('76942')
rescue Backwork::AuthError => e
  puts "Invalid API key: #{e.message}"
rescue Backwork::ValidationError => e
  puts "Invalid request: #{e.message}"
rescue Backwork::NotFoundError => e
  puts "Resource not found: #{e.message}"
rescue Backwork::RateLimitError => e
  puts "Rate limit exceeded: #{e.message}"
rescue Backwork::APIError => e
  puts "Backwork API error: #{e.message}"
end
```

## Configuration

`base_url` and `timeout` are optional; the values below are the defaults.

```ruby
client = Backwork::Client.new(
  api_key: ENV.fetch('BACKWORK_API_KEY'),
  base_url: 'https://backworkhealth.com/api/v1',
  timeout: 30
)
```

## Development

```bash
bundle install
ruby -c lib/backwork.rb
gem build backwork-sdk.gemspec
bundle exec rake build
```

## Release

1. Configure a RubyGems Trusted Publisher for `tylergibbs1/backwork-ruby`, workflow `release.yml`, environment `release`, gem name `backwork-sdk`.
2. Update `lib/backwork/version.rb`.
3. Push a matching tag, for example `v2.0.0`.
4. The release workflow builds and pushes the gem through RubyGems OIDC trusted publishing.

## Support

- Documentation: https://backworkhealth.com/docs
- Issues: https://github.com/tylergibbs1/backwork-ruby/issues
- Email: support@backworkhealth.com

## License

[MIT](LICENSE)

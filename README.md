# tableau-client

## Usage

### PAT Authentication

```ruby
$ bundle exec console
> server = TableauServerClient::Server.new(
    '<server_url>',
    content_url: '<site_name>',
    pat_name: '<token_name>',
    pat_secret: '<token_secret>'
  )
> site = server.site_by_name('your-site-name')
> site.workbooks.first.path
=> "sites/1c83a360-6f5f-4517-a329-c5f42ea21233/workbooks/02cb3598-616a-4d58-b1df-cf6d6dd90b7e"
```

### Password Authentication

```ruby
$ bundle exec console
> server = TableauServerClient::Server.new(
    '<server_url>',
    username: '<username>',
    password: '<password>'
  )
> site = server.sites.select {|s| s.name == 'Default'}.first
> site.workbooks.first.path
=> "sites/1c83a360-6f5f-4517-a329-c5f42ea21233/workbooks/02cb3598-616a-4d58-b1df-cf6d6dd90b7e"
> site.workbooks.first.name
=> "My Workbook"
```

## Release new version

```console
$ rake release
```

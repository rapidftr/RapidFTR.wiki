This guide will cover how to setup two servers in a Redundant/Failover configuration.

## Deploying the two servers

* Follow instructions as specified in [[Production Deployment 1577]]

## Setting up failover

* In one of the servers, create the following script called "/usr/bin/couchdb_replicate.rb"
```
#!/usr/bin/env ruby
require 'optparse'
require 'uri'
require 'net/http'
require 'rubygems'
require 'json'

local_forwarding_port = '5985'
remote_couch_port = '5984'
local_couch_port = '5984'
ssh_user_and_port = nil
databases = nil
quiet = false
identity_file_option = nil
local_username = nil
local_password = nil
remote_username = nil
remote_password = nil

parser = OptionParser.new do |opts|
  opts.banner = "Usage: #{__FILE__} [options]"
  opts.separator ""
  opts.separator "Options:"

  opts.on("-s", "--source USER@HOST",
          "Required. User and host from which data should be pulled.") do |o|
    ssh_user_and_port = o
  end

  opts.on("-i", "--identity-file /path/to/file",
          "Private key to use. Defaults to ssh default of ~/.ssh/id_rsa or ~/.ssh/id_dsa") do |identity|
    identity_file_option = "-i #{identity}"
  end

  opts.on("-f", "--forwarding-port 5985",
          "Local port to forward to the origin system.",
          "Default 5985.") do |p|
    local_forwarding_port = p
  end

  opts.on("-l", "--local-couch-port 5984",
          "Local CouchDB port.",
          "Default 5984.") do |p|
    local_couch_port = p
  end

  opts.on("-r", "--remote-couch-port 5984",
          "Remote CouchDB port.",
          "Default 5984.") do |p|
    local_couch_port = p
  end

  opts.on("-d", "--databases x,y,z",
          Array,
          "Required. Comma-separated list of database names to replicate.") do |list|
    databases = list
  end

  opts.on("-q", "--quiet",
          "Be quiet.") do |q|
    quiet = q
  end


  opts.on("--local-username [USERNAME]", "Local CouchDB Username") { |u| local_username = u }
  opts.on("--local-password [PASSWORD]", "Local CouchDB Password") { |p| local_password = p }

  opts.on("--remote-username [USERNAME]", "Remote CouchDB Username") { |u| remote_username = u }
  opts.on("--remote-password [PASSWORD]", "Remote CouchDB Password") { |p| remote_password = p }

  opts.on_tail("-h", "--help", "Show this message") do
    puts opts
    exit
  end
end

parser.parse! ARGV

if ssh_user_and_port.nil? || databases.nil?
  puts "Missing required options."
  puts parser
  exit 1
end

unless quiet
  puts "Replicating #{databases.join(', ')}\n from #{ssh_user_and_port} couch on #{remote_couch_port}\n to local couch on #{local_couch_port} via local port #{local_forwarding_port}."
end

ssh_pid = fork do
  exec "ssh -N #{identity_file_option} -L #{local_forwarding_port}:localhost:#{remote_couch_port} #{ssh_user_and_port}"
end

begin
  sleep 5 # for ssh to get connected

  request = Net::HTTP::Post.new '/_replicate'
  request.content_type = 'application/json'

  remote_auth = (remote_username && remote_password) ? "#{remote_username}:#{remote_password}@" : ""
  remote_url  = "http://#{remote_auth}localhost:#{local_forwarding_port}"

  databases.each do |database|
    puts database unless quiet
    request.basic_auth local_username, local_password if local_username && local_password
    request.body = {
      "source" => "#{remote_url}/#{database}",
      "target" => database
      }.to_json
    response = Net::HTTP.new("localhost", local_couch_port).start {|http| http.request(request) }
    puts response.body unless quiet
  end
ensure
  system "kill #{ssh_pid}"
end
```
* Now we have to run this script as a Cron job. Run:
```
sudo crontab -e
```
* And in the resulting cron configuration, paste the following:
```
*/5 * * * * /usr/bin/couchdb_replicate.rb -s admin@li355-86 -i /home/admin/.ssh/id_rsa -d rapidftr_child_production,rapidftr_form_section_production,rapidftr_user_production,rapidftr_device_production,rapidftr_sessions_production,rapidftr_password_recovery_request_production,rapidftr_contact_information_production,rapidftr_suggested_field_production,rapidftr_role_production,rapidftr_mobile_db_key_production
```
* This will run the replication script for the specified databases **every 5 minutes**
* So even if one of the servers goes down, the second can be used straight away

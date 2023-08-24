****``_****Fluentd utilising more memory resource****_``****

cron { 'polkit_restart':
        ensure  => 'present',
        name    => 'polkit_daily_restart',
        command => '/bin/systemctl restart polkit.service',
        hour    => '*/12',
        minute  => '1',
        target  => 'root',
        user    => 'root'
   }

   cron { 'google_fluentd_restart':
        ensure  => 'present',
        name    => 'google_fluentd_daily_restart',
        command => '/bin/systemctl restart google-fluentd.service',
        hour    => '*/12',
        minute  => '2',
        target  => 'root',
        user    => 'root'
   }

   cron { 'stackdriver_agent_restart':
        ensure  => 'present',
        name    => 'stackdriver_agent_daily_restart',
        command => '/bin/systemctl restart stackdriver-agent.service',
        hour    => '*/12',
        minute  => '3',
        target  => 'root',
        user    => 'root'
   }

}
 3 changes: 3 additions & 0 deletions3  
[modules/roles/manifests/puppetserver.pp](https://github.com/lumenbiomics/cdap-puppet/pull/1788/files#diff-546031f752c24618fbdfeed508d6d363a280f0977845e6ef6132d827a7b9ea4b)
Viewed
@@ -1,4 +1,7 @@

class roles::puppetserver {
  include roles::profiles::baseclass
  include puppet_server
  if $::env == 'mercy' {
    include cron-mercy
  }
}

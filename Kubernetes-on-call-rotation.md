## Kubernetes "first responder" rotation

Kubernetes has generated a lot of public traffic: email, pull-requests, bugs, etc.  So much traffic that it's becoming impossible to keep up with it all!  This is a fantastic problem to have.  In order to be sure that SOMEONE, but not EVERYONE on the team is paying attention to public traffic, we have instituted a "first responder" rotation.

Please read the [notes on OSS collaboration](https://github.com/kubernetes/kubernetes/blob/master/docs/devel/collab.md), particularly the bits about hours.  Specifically, each rotation is expected to be active primarily during work hours, less so off hours.

During regular workday work hours of your shift, your _primary_ responsibility is to monitor the below-detailed traffic sources.  You can check traffic in the evenings if you feel so inclined, but it is not expected to be as highly focused as work hours.  For weekends, you should check traffic very occasionally (e.g. once or twice a day).  Again, it is not expected to be as highly focused as workdays.  It is assumed that over time, everyone will get weekday and weekend shifts, so the workload will balance out.

If you can not serve your shift, and you know this ahead of time, it is your responsibility to find someone to cover and to change the rotation.  If you have an emergency, your responsibilities fall on the secondary rotation.

## Traffic sources and responsibilities

   * GitHub [https://github.com/kubernetes/kubernetes/issues](issues) and [https://github.com/kubernetes/kubernetes/pulls](pull requests):  Your job is to be the first responder to all new issues and PRs.  If you are not equipped to do this (which is fine!), it is your job to seek guidance!.
      * All incoming issues should be tagged with the right labels:
         * a team label (team/X)
           * Current teams and team assignments also have corresponding github teams
             * [Google teams](https://github.com/orgs/kubernetes/teams?utf8=%E2%9C%93&query=goog-)
             * [Redhat teams](https://github.com/orgs/kubernetes/teams?utf8=%E2%9C%93&query=rh-)
             * [SIGs](https://github.com/orgs/kubernetes/teams?utf8=%E2%9C%93&query=sig-)
         * the kind/support label if it is a request for help, rather than a code or doc bug
         * a priority label (priority/pX) is optional.  If not applied the owner of that team will manage priorities.
         * issues do not need a reviewer assigned initially
      * All incoming PRs should be assigned a reviewer. 
        * An auto-assigner is [in progress](https://github.com/kubernetes/kubernetes/pull/12365/files)
        * When in doubt, choose a TL or team maintainer of the most relevant team; they can delegate
   * [http://stackoverflow.com/questions/tagged/kubernetes](StackOverflow): Your job is to watch for new topics.  If you are not equipped to respond, it is your job to redirect to someone who can.
   * [irc://irc.freenode.net/#google-containers](IRC) (irc.freenode.net #google-containers): Your job is to be on IRC, watching for questions and answering or redirecting as needed.
   * [https://groups.google.com/forum/#!forum/google-containers](Email/Groups): Your job is to watch for new questions.  If you are not equipped to respond, it is your job to redirect to someone who can.

In general, direct support questions to:
1. Documentation, such as the [user guide](../docs/user-guide/README.md) and [troubleshooting guide](../docs/troubleshooting.md)
2. Stackoverflow

In addition to stackoverflow responses, it may also be useful to document answers to common questions in our checked-in documentation or FAQs on the wiki.

If you are not on duty you *DO NOT* need to do these things.  You are free to focus on "real work".

## Contact information

[@k8s-oncall](https://github.com/k8s-oncall) will reach the current person on call.


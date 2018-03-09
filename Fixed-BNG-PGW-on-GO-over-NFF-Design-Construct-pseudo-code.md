# Refer High Level Design Document @
https://github.com/intel-go/nff-go/blob/fixed_bng/Fixed-BNG-PGW_GO-NFF.pptx

# Notes from meeting with Chris Chase on Feb 19, 2018
- sla-profile "xxx"
	e.g. File "FPD36_vbng_sla_profiles.cfg"
			sla-profile "UV_45M-SC_NoVid_VOIP_S17" create
	"xxx" will map tp IMSI

- Each sla-profile will list out the ip-filter & qos tag e.g. "qos 3513"

- The ip-filter match/action are defined in the "FPD36_vBng_ipv4_acl.cfg" files

- File FPD36_vBng_ipv4_acl_infra.cfg includes (embeds) different ip-filters by description
	e.g. Line 120: 			embed-filter 400 #IngressDenyHugeIcmpIgmpSsrLsrDhcpBootStrap_MS
	#"IngressDenyHugeIcmpIgmpSsrLsrDhcpBootStrap_MS" is referenced in file "FPD36_vBng_ipv4_acl.cfg"
	e.g
		configure filter
		ip-filter 400 create
			description "IngressDenyHugeIcmpIgmpSsrLsrDhcpBootStrap_MS"
			scope embedded
			entry 100 create
				description "Protocol 01_Drop Huge ICMP Packets"
				match protocol icmp
					fragment true
				exit
				action drop
			exit

- The qos tags are defined in the "FPD36_vBng_routed_qos.cfg" files

## BNG-NFF Rule Processing:

Notes from Chris Chase Call:
12:55 PM Friday, February 23, 2018
Subscriber Context::
	IMSI=Key_id::sla_profile_id::acl_profile_idx::qos_profile {counters, queues(shaper), metering}; quotas/subscriber
Subscriber Subnets::
	HOME_NW_DST_IP::
	UE IPv4 /32, UE IPv6 /64,
	RG WAN IPv4 /32, RG WAN IPv6 /64, RG LAN /60,
	optional: IPv4 static LAN /29
E.g:
	HOME_NW_DST_IP = 192.168.122.120
	HOME_NW_DST_IP = 12.10.10.10
---------------------------------------------------------------

## BNG-NFF Flow Processing Construct::
sla_profile.cfg::
	sla_profile_id=ppp
	# PRECEDENCE=<HIGH=1::LOW=255>
	acl_rule_idx=nnnn
	qos_idx=mmm

acl_profile.cfg::
	sla_profile_id="String"
	acl_rule_idx=
	Direction=Ingress/Egress
	REMOTE_IP=
	REMOTE_PROT=
	PROTO=
	LOCAL_IP=
	LOCAL_PROT=
	PROTO=
	ACTION= enum {
		DROP,
		PROCESS
	};

qos_profile.cfg::
	sla_profile_id="String"
	qos_idx=
	CIR=
	MBR=

struct bng_acl_profile {
	uint8_t acl_rule_idx;
	DIRECTION= enum {
		UPLINK,
		DOWNLINK
	};
	inet_addr acl_remote_ip;
	uint16_t acl_remote_port;
	uint16_t acl_remote_proto;
	inet_addr acl_local_ip;
	uint16_t acl_local_port;
	uint16_t acl_local_proto;
	ACTION= enum {
		DROP,
		PROCESS
	};
	enum rating_grp;
	uint16_t quota;
}bng_acl_profile_t

struct bng_qos_profile {
	char *sla_profile_id;
	uint8_t qos_idx;
	uint16_t qos_cir;
	uint16_t qos_mbr;
}bng_qos_profile_t

## /* External Databases RADIUS accessible */
struct sla_profile_def {
	uint16_t bng_id;
	char *sla_profile;
	uint16_t sla_profile_id;
	struct bng_acl_profile acl_profile;
	struct bng_qos_profile qos_profile;
}
struct sla_profile_def sla_profile_db[ALL_SLA_DEF];

typedef inet_addr home_subnet_t;
struct imsi_bng {
	uint16_t bng_id;
	unit64_t imsi;
	home_subnet_t home_subnet_lst[MAX_HOME_NETS];
}
struct imsi_bng imsi_LDAP[ALL_IMSI];

struct sla_bng {
	uint16_t bng_id;
	unit64_t imsi;
	char *sla_profile;
	}
struct sla_bng sla_LDAP[ALL_SLA];

/* Data structure relations */
imsi :: sla_profile :: acl :: qos mapping:
	ix imsi :: 1x sla_profile_id;				where i > 0
	ix sla_profile_id :: 1x acl_rule_idx;	where i > 0
	ix sla_profile_id :: 1x qos_idx;		where i > 0

struct subs_ctxt {
	uint64_t imsi;
	home_subnet_t subs_ctxt_net_lst[MAX_HOME_NETS];
	uint16_t subs_ctxt_sla_idx;
	bng_acl_profile_t subs_ctxt_acl_prfl;
	bng_qos_profile_t subs_ctxt_qos_prfl;
}subs_ctxt_t;

pkt_info {
	subs_ctxt_t pkt_subs_ctxt;
	bng_acl_profile_t pkt_acl_prfl;
	bng_qos_profile_t pkt_qos_prfl;
}

## /* BNG local tables and databases provisioned over RADIUS */
struct imsi_profile {
	uint64_t imsi;
	struct imsi_bng imsi_bng_local;
	char *sla_profile;
}
struct imsi_profile imsi_profile_grp[MAX_BNG_IMSI];
struct sla_profile_def bng_sla_profile[MAX_BNG_PRFL];

	/* Provision imsi_profile.imsi, imsi_profile.imsi_bng_local from imsi_LDAP */
	for(i=0; i<MAX_BNG_IMSI; i++) {
		imsi_profile_grp[i].imsi = 
			radius_get(imsi_LDAP, bng_id, i);
		imsi_profile_grp[i].imsi_bng_local = 
			radius_get(imsi_LDAP, bng_id, i);
	}
	/* Provision imsi_profile.sla_profile from sla_LDAP */
	for(i=0; i<MAX_BNG_IMSI; i++) {
		imsi_profile_grp[i].sla_profile = 
			radius_get(sla_LDAP, bng_id, i);
	}
	/* Provision bng sla_profiles hash */
bng_sla_hash::
	key= char *sla_profile;
	value= struct sla_profile_def bng_sla_profile;
	create(rte_hash= 
		bng_sla_hash, size= MAX_BNG_PRFL * sizeof(sla_profile_def);
	
	for(i=0; i<MAX_BNG_PRFL; i++) {
		bng_sla_profile[i] = radius_get(sla_profile_db, bng_id, i);
		update(rte_hash= bng_sla_hash,
			key= bng_sla_profile[i].sla_profile, 
			value= bng_sla_profile[i]
			)
	}

### /* Create subscriber context from imsi_profile_grp[MAX_BNG_IMSI] && bng_sla_hash */
subs_ctxt_hash::
	key= imsi;
	value= subs_ctxt_t
	create(rte_hash= subs_ctxt_hash, size= MAX_BNG_IMSI * sizeof(subs_ctxt_t);

	subs_ctxt_t tmp_subs_ctxt;
	for(i=0; i<MAX_BNG_IMSI; i++) {
		tmp_subs_ctxt.imsi = imsi_profile_grp[i].imsi;
		for(j=0; j<MAX_HOME_NETS; j++) {
			tmp_subs_ctxt.subs_ctxt_net_lst[j] = 			
				imsi_profile_grp[i].imsi_bng_local.home_subnet_lst[j];
		}
		struct sla_profile_def subs_ctxt_sla = 
			get(rte_hash= bng_sla_hash,
				key= imsi_profile_grp[i].sla_profile);
		tmp_subs_ctxt.subs_ctxt_sla_idx = 
			subs_ctxt_sla.sla_profile_id;
		tmp_subs_ctxt.subs_ctxt_acl_prfl = 
			subs_ctxt_sla.acl_profile;
		tmp_subs_ctxt.subs_ctxt_qos_prfl = 
			subs_ctxt_sla.qos_profile;
		update(rte_hash= subs_ctxt_hash,
			key= imsi_profile_grp[i].imsi,
			value= tmp_subs_ctxt
			);
	}
	
### /* Build sla_profile_hash for packet processing from imsi_profile_grp[MAX_BNG_IMSI] && subs_ctxt_hash 
Note: Number of sla_profile_hash entries = MAX_BNG_IMSI * MAX_HOME_NETS 
*/
sla_profile_hash::
	key= home_subnet_t
	value= subs_ctxt_t
	create(rte_hash= sla_profile_hash, 
		size= MAX_BNG_IMSI * MAX_HOME_NETS * sizeof(subs_ctxt_t)
		);
	
	home_subnet_t tmp_subnet_lst[MAX_HOME_NETS];
	subs_ctxt_t tmp_subs_ctxt;
	for(i=0; i<MAX_BNG_IMSI; i++) {
		for(j=0; j<MAX_HOME_NETS; j++) {
			tmp_subnet_lst[j] = 			
				imsi_profile_grp[i].imsi_bng_local.home_subnet_lst[j];
			tmp_subs_ctxt = get(rte_hash= subs_ctxt_hash,
							key= imsi_profile_grp[i].imsi);
			update(rte_hash= sla_profile_hash,
				key= tmp_subnet_lst[j]
				value= tmp_subs_ctxt
				);
		}
	}
	
## Packet Walk:
SGi IP_PDU:
	IP_Payload | PROTO | SRC_IP=AS_IP | DST_IP=HOME_NW_DST_IP= UE_IP
	IF pre-filter Stage:
		if(HOME_NW_DST_IP != BNG_POOL) {
			discard();	// ASR- Fix this logic
		} else if(HOME_NW_DST_IP == LOCAL_SUBNET) {
			/* ASR- Discuss with Areg, James et al. Packet should be handled by kernel.
				kernel will send packet to pre-defined local subnet
			*/
			sendto_kernelnw();
		} else if {
			subs_ctxt_t pktproc_subs_ctxt;
			pktproc_subs_ctxt = get(rte_hash= sla_profile_hash,
							key=HOME_NW_DST_IP);
			uint16_t sla_profile_id = pktproc_subs_ctxt.subs_ctxt_sla_idx;
			bng_acl_profile_t pkt_acl = pktproc_subs_ctxt.subs_ctxt_acl_prfl;
			bng_qos_profile_t pkt_qos = pktproc_subs_ctxt.qos_idx;
			update_pkt_info(pkt_acl, pkt_qos, pktproc_subs_ctxt, &pkt_info);
			enqueue_pkt();
		}

	### Pkt Forwarding Stage:
		if(pkt_info.drop) {
			discard();
		} else {
			update_cdr_record();
			enqueue_pktmtr();
		}
		dequeue_pktmtr();
		encap_pkt();
		update_next_hopinfo();

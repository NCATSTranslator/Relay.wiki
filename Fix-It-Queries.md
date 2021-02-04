Use cases gathered from the September 2020 Translator Relay
More details can be found here: https://drive.google.com/drive/folders/1nn2RzNTMo72BcWA9VdcNOFR0JGjCm8la?usp=sharing
## Subclasses of Viral Hemorrhagic Hantavirus
`{
  "message": {
    "query_graph": {
      "nodes": {
        "n00": {
          "id": "MONDO:0005784",
          "category": "biolink:Disease"
        },
        "n01": {
          "category": "biolink:Disease"
        }
      },
      "edges": {
        "e00": {
          "subject": "n00",
          "object": "n01",
          "predicate":"biolink:subclass_of"
        }
      }
    }
  }
}`

## Drugs that treat Cytomegalovirus but are contraindicated for pregnancy
`{
	"message": {
		"query_graph": {
			"nodes": {
				"n0": {
					"id": "MONDO:0005132",
					"category":"biolink:Disease"
				},
				"n1": {
					"category": "biolink:ChemicalSubstance"
				},
				"n2": {
					"id": "UMLS:C0032961",
					"category":"biolink:Disease"
				}
			},
			"edges": {
				"e01": {
					"subject": "n1",
					"object": "n0",
					"predicate":"biolink:treats"
				},
				"e02": {
					"subject": "n1",
					"object": "n2",
					"predicate": "biolink:contraindicated_for"
				}
			}
		}
	}
}`
## Genes Associated with Atrial Fib
`{
        "message": {
            "query_graph": {
                "edges": {
                    "e00": {
                        "subject": "n00",
                        "object": "n01",
                        "predicate": "biolink:condition_associated_with_gene"
                    }
                },
                "nodes": {
                    "n00": {
                        "id": "MONDO:0004981",
                        "category": "biolink:Disease"
                    },
                    "n01": {
                        "category": "biolink:Gene"
                    }
                }
            }
        }
    }`
Results: https://ars.transltr.io/ars/api/messages/29f446ab-4479-4626-9f58-6dfa9ba3e183?trace=y
## Aragorn Mult-hop
`{
  "message": {
    "query_graph": {
      "nodes": {
        "n00": {
          "id": "MONDO:0002715"
        },
        "n01": {
          "category": "biolink:ChemicalSubstance"
        },
        "n02": {
          "category": "biolink:Gene"
        }
      },
      "edges": {
        "e00": {
          "predicate": "biolink:correlated_with",
          "subject": "n00",
          "object": "n01"
        },
        "e01": {
          "predicate": "biolink:related_to",
          "subject": "n01",
          "object": "n02"
        }
      }
    }
  }
}`
## Condition Associated With Gene Breast Cancer
`{
        "message": {
            "query_graph": {
                "edges": {
                    "e00": {
                        "subject": "n00",
                        "object": "n01",
                        "predicate": "biolink:condition_associated_with_gene"
                    }
                },
                "nodes": {
                    "n00": {
                        "id": "MONDO:0007254",
                        "category": "biolink:Disease"
                    },
                    "n01": {
                        "category": "biolink:Gene"
                    }
                }
            }
        }
    }`
Results: https://ars.transltr.io/ars/api/messages/9a697020-686b-4ac5-bac7-8bc3cd66f942?trace=y

## Gene Associated with Condition (Breast Cancer)
`{
  "message": {
    "query_graph": {
      "edges": {
        "e0": {
          "predicate": "biolink:gene_associated_with_condition",
          "subject": "n0",
          "object": "n1"
        }
      },
      "nodes": {
        "n0": {
          "category": "biolink:Gene"
        },
        "n1": {
          "category": "biolink:Disease",
          "id": "MONDO:0007254"
        }
      }
    }
  }
}`
Results: https://ars.transltr.io/ars/api/messages/5b883c4c-342c-4237-bb88-3f613fac91fe?trace=y

## Drugs to treat Alzheimer's 
`{
        "message": {
            "query_graph": {
                "edges": {
                    "e00": {
                        "subject": "n01",
                        "object": "n00",
                        "predicate": "biolink:treats"
                    }
                },
                "nodes": {
                    "n00": {
                        "id": "MONDO:0004975",
                        "category": "biolink:Disease"
                    },
                    "n01": {
                        "category": "biolink:ChemicalSubstance"
                    }
                }
            }
        }
    }`
Results https://ars.transltr.io/ars/api/messages/b79d9200-e394-4a96-81ba-c5ee1a62709d?trace=y

## Chemicals connected with Dementia
`{
        "message": {
            "query_graph": {
                "edges": {
                    "e00": {
                        "subject": "n00",
                        "object": "n01"
                    }
                },
                "nodes": {
                    "n00": {
                        "id": "MONDO:0001627",
                        "category": "biolink:Disease"
                    },
                    "n01": {
                        "category": "biolink:ChemicalSubstance"
                    }
                }
            }
        }
    }`
Results (fail due to timeout in ARS) https://ars.transltr.io/ars/api/messages/5c09cd57-6135-4c0a-a819-46c8493b46dd?trace=y

## Edges Between Bupivacaine and LRP15
`{
    "message": {
        "query_graph": {
            "nodes": {
                "n0": {
                    "category": "biolink:ChemicalSubstance",
                    "id": "CHEBI:3215"               
                },
                "n3": {
                    "id": "PR:000031567",
                    "category": "biolink:GeneOrGeneProduct"
                 }
            },
            "edges": {
                "e03": {
                    "subject": "n0",
                    "object": "n3"
                }
            }
        }
    }
}`
Results: https://ars.transltr.io/ars/api/messages/7c4dbc36-88c2-40a0-a3e3-28c89f66fd0d?trace=y

## Drugs Associated with Decreased Risk for Atrial Fib 
`{
  "message": {
    "query_graph": {
      "edges": {
        "e00": {
          "subject": "n00",
          "object": "n01",
          "predicate": "biolink:associated_with_decreased_risk_for"
        }
      },
      "nodes": {
        "n00": {
          "category": "biolink:Drug"
        },
        "n01": {
          "category": "biolink:Disease",
          "id": "MONDO:0004981"
        }
      }
    }
  }
}`

Results: https://ars.transltr.io/ars/api/messages/7c4dbc36-88c2-40a0-a3e3-28c89f66fd0d?trace=y

## Drugs that treat OCD and its Phenotypes (Triangular Query)
`{
    "message": {
    "query_graph": {
      "nodes": {
        "n0": {
          "id": "MONDO:0008114",
          "category": "biolink:Disease"
        },
        "n1": {
          "category": "biolink:PhenotypicFeature"
        },
        "n2": {
          "category": "biolink:ChemicalSubstance"
        }
      },
      "edges": {
        "e01": {
          "subject": "n0",
          "object": "n1",
          "predicate": "biolink:has_phenotype"
        },
        "e02": {
          "subject": "n2",
          "object": "n1",
          "predicate": "biolink:treats"
        },
        "e03": {
          "subject": "n2",
          "object": "n0",
          "predicate": "biolink:treats"
        }
      }
    }
  }
}`


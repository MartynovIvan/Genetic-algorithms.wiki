In this example we try to find the minimum value of the function:
cos(0.5 + sin(x))*cos(x);

The graph of function 5.2.1, in the range of [0, 2π], is shown in figure 5.2.1
and the listing beneath shows the GA implementation which will minimize the
function.

The GA works with 1 × 1 DoubleChromosomes whose values are restricted
to the range [0, 2π].

+---------------------------------------------------------------------------+

|  Time statistics                                                          |

+---------------------------------------------------------------------------+

|             Selection: sum=0,030529239000 s; mean=0,001453773286 s        |

|              Altering: sum=0,061294729000 s; mean=0,002918796619 s        |

|   Fitness calculation: sum=0,022110854000 s; mean=0,001052897810 s        |

|     Overall execution: sum=0,115306509000 s; mean=0,005490786143 s        |

+---------------------------------------------------------------------------+

|  Evolution statistics                                                     |

+---------------------------------------------------------------------------+

|           Generations: 21                                                 |

|               Altered: sum=3 916; mean=186,476190476                      |

|                Killed: sum=0; mean=0,000000000                            |

|              Invalids: sum=0; mean=0,000000000                            |

+---------------------------------------------------------------------------+

|  Population statistics                                                    |

+---------------------------------------------------------------------------+

|                   Age: max=8; mean=1,098952; var=1,951823                 |

|               Fitness:                                                    |

|                      min  = -0,938171897696                               |

|                      max  = 0,938149419826                                |

|                      mean = -0,895042388781                               |

|                      var  = 0,032072896810                                |

|                      std  = 0,179089075072                                |

+---------------------------------------------------------------------------+

[[[3.38912578338098]]] --> -0.9381718976956661

The GA will generated an console output like above. The exact result of the
function–for the given range–will be 3.389, 125, 782, 8907, 939... You can also see,
that we reached the final result after 19 generations.

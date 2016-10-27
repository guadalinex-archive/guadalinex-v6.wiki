En este apartado se comprueba la integración del cliente @firma con el navegador web firefox y la máquina virtual java en Guadalinex v6.

| Ver. @firma | Ver. Java | Ver. firefox | Algoritmo    | Formato                           | Modo      | Tipo operación | Formato fichero | Fichero firma | Nodos | Firma cargada | Resultado                         |
|-------------|-----------|--------------|--------------|-----------------------------------|-----------|----------------|-----------------|---------------|-------|---------------|-----------------------------------|
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | SHA1 con RSA                      | Explícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | SHA1 con RSA                      | Implícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | CAdES                             | Explícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | CAdES                             | Implícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XAdES/XAdES Detached              | Explícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XAdES/XAdES Detached              | Implícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XAdES Enveloped                   | Explícita | -              | txt             | -             | -     | -             | Incompatible Formato/Modo         |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XAdES Enveloped                   | Implícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XAdES Enveloping                  | Explícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XAdES Enveloping                  | Implícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XAdES Externaly Detached          | Explícita | -              | txt             | -             | -     | -             | No admite contenido implícito     |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XAdES Externaly Detached          | Implícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XMLDSig Detached                  | Explícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XMLDSig Detached                  | Implícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XMLDSig Enveloped                 | Explícita | -              | txt             | -             | -     | -             | Incompatible Formato/Modo         |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XMLDSig Enveloped                 | Implícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XMLDSig Enveloping                | Explícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XMLDSig Enveloping                | Implícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XMLDSig Externally Detached       | Explícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | XMLDSig Externally Detached       | Implícita | -              | txt             | -             | -     | -             | No admite contenido implícito     |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | Adobe PDF                         | Explícita | -              | pdf             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | Adobe PDF                         | Implícita | -              | pdf             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | ODF (OpenDocument Formal)         | Explícita | -              | odf             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | ODF (OpenDocument Formal)         | Implícita | -              | odf             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | Ninguno (sólo válido para firmar) | Implícita | -              | txt             | -             | -     | -             | OK                                |
| 3.0.0 beta1 | 3.0.0 b1  | 3.0.16       | SHA1 con RSA | Ninguno (sólo válido para firmar) | Explícita | -              | txt             | -             | -     | -             | No se soportan firmas sin formato |
| -           | -         | -            | -            | -                                 | -         | -              | -               | -             | -     | -             | -                                 |



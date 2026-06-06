# ilisp - Front-end for Inferior Lisp.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-ilisp VERSION 1.39 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_ilisp "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME ilisp
  VERSION 1.39
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES xemacs-base mail-lib fsf-compat eterm sh-script
  MAINTAINER "ilisp Maintainers <ilisp@cons.org>"
  AUTHOR_VERSION 5.12.0

  ELCS
    ilxemacs.elc ilcompat.elc completer.elc comint-ipc.elc bridge.elc
    ilisp-def.elc ilisp-sym.elc
    ilisp-inp.elc ilisp-ind.elc ilisp-prc.elc ilisp-val.elc
    ilisp-out.elc ilisp-mov.elc
    ilisp-key.elc ilisp-prn.elc ilisp-low.elc ilisp-doc.elc
    ilisp-ext.elc ilisp-mod.elc ilisp-dia.elc ilisp-cmt.elc
    ilisp-rng.elc ilisp-hnd.elc ilisp-utl.elc ilisp-cmp.elc
    ilisp-kil.elc ilisp-snd.elc ilisp-xfr.elc ilisp-hi.elc
    ilisp-aut.elc ilisp-mnb.elc ild.elc
    ilisp-cl.elc ilisp-ccl.elc ilisp-cmu.elc ilisp-sbcl.elc
    ilisp-chs.elc ilisp-acl.elc ilisp-kcl.elc ilisp-hlw.elc
    ilisp-luc.elc ilisp-xls.elc ilisp-openmcl.elc ilisp-sch.elc
    ilisp-cl-easy-menu.elc ilisp-scheme-easy-menu.elc ilisp-imenu.elc
    ilisp.elc

  ELCS_1 extra/hyperspec.elc extra/cltl2.elc
  ELCS_1_DEST "ilisp/extra"

  PRELOADS -l ilisp-def -l ilisp-dia -l comint

  EXPLICIT_DOCS docs/ilisp.texi

  DATA_FILES pictures/ilisp*
  DATA_DEST "ilisp"
)
